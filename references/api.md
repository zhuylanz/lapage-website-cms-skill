# LaPage Website CMS: API essentials

Condensed reference for the LaPage Website CMS agent API. Never print or log the token.

## Base and auth

- Base URL: `LPW_API_URL` from the site's env; `https://website-api.lapage.vn` when unset (the SDK default).
- Headers: `Authorization: Bearer $LPW_TOKEN` (an `lpw_st_` token; the scheme is case-insensitive), `X-LPW-Actor: <agent name>` (max 80 chars), `Content-Type: application/json`. Never send a cookie with the token (400 `credentials_mixed`).
- **First call:** `GET /sync/v1/site` answers `{workspaceId, siteId, handle, name, defaultLocale, locales}`.
- `$SITE` = `/v1/workspaces/{workspaceId}/sites/{siteId}`. Another site or workspace in the path: 404 `site_not_found`.
- The token is an editor on its own site. Failed-token limit: 10 in 5 minutes, then 429 `site_token_attempts` (`Retry-After: 300`).

```sh
curl -sS -H "Authorization: Bearer $LPW_TOKEN" "$API/sync/v1/site"
curl -sS -H "Authorization: Bearer $LPW_TOKEN" -H "X-LPW-Actor: my-agent" "$API$SITE"
```

## Envelope and codes

Success `{"status":"success","data":...}`; error `{"status":"error","message":"(Vietnamese)","code":"...","data":...,"fields":{...}}`; `204` has no body.

| Status and code | Meaning |
| --- | --- |
| 400 `credentials_mixed`, `site_archived`, `website_url_missing`, `unpublish_before_publish`, or `fields` | Bad request; read `fields`. |
| 401 `site_token_invalid` / `site_token_required` | Bad or missing token. Do not retry. |
| 403 `site_token_forbidden` | People-only route or field (`status`, `websiteUrl`). |
| 403 `locales_from_code` | Locale change refused. |
| 403 `embed_block_admin_only` | The `embed` block is admin only. |
| 404 `site_not_found`, `not_found`, `post_not_found`, `post_locale_not_found`, `file_not_found`, `term_not_found`, `author_not_found`, `revision_not_found` | Missing, or another site. |
| 409 `draft_conflict`, `site_data_conflict` | Someone saved since your `draftRev` / `rev`: reload and re-apply. |
| 409 `slug_taken`, `slug_in_trash`, `media_in_use`, `folder_not_empty`, `post_type_not_in_code`, `erp_not_linked`, `post_published` (unpublish every locale before deleting) | Conflict; `data` says what. |
| 413 | Upload too large. |
| 429 `site_token_attempts` | Too many wrong tokens. |

## Not allowed (403 `site_token_forbidden`, or 404 in another workspace)

`/v1/me`, `/v1/workspaces`, workspace `session`, `audit`, site list/create, `POST $SITE/token` (rotate), `PATCH $SITE {"status"}` (archive), `PATCH $SITE {"websiteUrl"}` (the CMS sends the token there), `erp` link, `products...` screen (product reads are the picker only), `$SITE/trash/...` (list, restore, delete forever). Locales: only the website's code sets them (403 `locales_from_code`).

## Settings

- `GET $SITE`: `{id,name,websiteUrl,defaultLocale,locales,fallback,timezone,status,revalidate,hiddenLocales,manifest,tokenChange}`. `?for=editor` pulls the website's config first.
- `PATCH $SITE` `{"name","timezone"}` only (`status`, `websiteUrl`: 403 `site_token_forbidden`; locale fields: 403 `locales_from_code`).
- `GET $SITE/token`: token details, never the secret.
- `POST $SITE/manifest/reload`: `{outcome: applied|unchanged|failed|not_supported, manifest}`. Rarely needed: post create, locale save, post PATCH and duplicate pull the website's config first by themselves (at most 3 s; a failed pull never fails the write).

## Types

- `GET $SITE/post-types`, `GET $SITE/post-types/{key}`: `{key,route,hasCategories,hasTags,names,inCode}`.
- `GET $SITE/block-types`: `{key,name,fields:[{key,type,required,...}],adminOnly}`. Keys: `rich_text` (`body` markdown), `image` (`image` asset id, `caption`), `gallery` (`images`), `video_embed` (`url`), `cta` (`heading`,`text`,`buttonLabel`,`buttonUrl`), `faq` (`items:[{question,answer}]`), `product_grid` (`productIds` or `category`), `product_feature` (`productId`), `app` (`app`,`props`), `embed` (admin only).

## Posts

Post: `{id,postType,metadata,categoryIds,tagIds,authorIds,order,locales:{<loc>:{title,slug,path,excerpt,metadata,blocks,seo,status,draftRev,publishAt,unpublishAt,publishedAt,render,...}}}`. `status`: `draft|scheduled|published`. Block: `{id,type,data}` (unique ids, e.g. `b1`).

| Call | Notes |
| --- | --- |
| `GET $SITE/posts?postType=&locale=&status=draft\|scheduled\|published\|review&q=&categoryId=&tagId=&authorId=&cursor=&limit=` | `{items,nextCursor}` |
| `GET $SITE/posts/counts`, `GET $SITE/posts/{id}` | |
| `POST $SITE/posts` `{"postType","locale","title","slug":""}` | 201, new draft |
| `PUT $SITE/posts/{id}/locales/{loc}` `{draftRev,title,slug,excerpt,metadata,blocks,seo:{title,description,imageId,canonical,noindex},copyFrom,publishAt}` | Save a draft; left-out keys keep their value; `blocks`/`seo` replace whole. Translate = this call on another locale (`copyFrom` starts from a locale). |
| `PATCH $SITE/posts/{id}` `{metadata,categoryIds,tagIds,authorIds,order}` | Shared parts |
| `POST .../locales/{loc}/submit` | Ask for review |
| `POST .../locales/{loc}/schedule` `{"publishAt":"RFC3339","unpublishAt":null}` | Goes live later |
| `POST .../locales/{loc}/publish` | Live now. Only when the user asked. |
| `POST .../locales/{loc}/unpublish` | Off the site, draft stays |
| `POST .../locales/{loc}/discard` | Drop unpublished edits: a published locale resets to its published version (scheduled update cancelled); a never-published locale is removed (the whole post if it was the only one; token removals go to the trash). 409 when there is nothing to discard or the draft is scheduled. Ask the user first. |
| `GET .../locales/{loc}/revisions`, `GET .../revisions/{rev}`, `POST .../revisions/{rev}/restore` | Restore makes a draft, does not publish |
| `POST $SITE/posts/{id}/duplicate` | 201 |
| `POST .../locales/{loc}/preview-url` | `{"url"}`, signed, 10 minutes |
| `DELETE $SITE/posts/{id}/locales/{loc}` | Remove one locale |
| `DELETE $SITE/posts/{id}` | 204, to the trash for 30 days; only people restore. Deleting a term, author or file it used makes the restore inexact. |

## Terms and authors

- `GET|POST $SITE/terms` (`?kind=category|tag&postType=`), `GET|PATCH|DELETE $SITE/terms/{id}`. Create: `{"kind","postType","parentId","locales":{"vi":{"name","slug","description"}}}`.
- `GET|POST $SITE/authors`, `GET|PATCH|DELETE $SITE/authors/{id}`. Create: `{"avatarId","locales":{"vi":{"name","slug","title","bio"}}}`. Terms and authors delete at once.

## Site data (menus, redirects, page copy)

- `GET $SITE/site-data` (summary), `.../site-data/config`, `.../site-data/{loc}` (merged data and schema: read it to find the menu section), `.../site-data/overrides/{loc}`, `.../site-data/{loc}/broken-links`.
- `PATCH $SITE/site-data/overrides/{loc}` `{"data":{merge patch},"rev":N}`: objects merge, `null` removes an override, other values (arrays too) replace. Redirects: `{"data":{"redirects":[{"from":"/old","to":"/new","status":301}]}}`, the array replaces the old one (read it first); `status` 301/302/307/308.

## Media

- `GET|POST $SITE/media/folders`, `PATCH|DELETE .../folders/{id}`.
- `GET $SITE/media/assets?folderId=&root=true&q=&kind=image|file&cursor=&limit=`.
- `POST $SITE/media/assets`: multipart, `file` parts (max 20) and optional `folderId`; 201 with assets (`id,url,variants,status`).
- `PATCH .../assets/{id}` `{"filename","folderId","focalPoint":{"x","y"},"locales":{"vi":{"alt","caption"}}}`; `POST .../assets/move` `{"ids","folderId"}`; `GET .../assets/{id}/usage`; `GET .../storage`.
- `DELETE .../assets/{id}`: 204, to the trash for 30 days (its URL keeps working until the purge); 409 `media_in_use` if a post uses it.

```sh
curl -sS -X POST -H "Authorization: Bearer $LPW_TOKEN" -H "X-LPW-Actor: my-agent" -F "file=@./hero.jpg" "$API$SITE/media/assets"
```

## ERP product picker

`GET $SITE/erp/products?q=&category=&ids=&cursor=&limit=&sort=&locale=` and `GET $SITE/erp/categories`: for `product_grid` / `product_feature` blocks. 409 `erp_not_linked` when the site has no ERP channel.
