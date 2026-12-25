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
| 403 `site_token_forbidden` | People-only route or field (`customers...`, `leadEmail`). |
| 403 `website_url_from_code` | Nobody sets the address here: the website's code announces it. |
| 422 `validation_failed` | The message names each wrong part, for example `fields.year`. |
| 403 `locales_from_code` | Locale change refused. |
| 403 `embed_block_admin_only` | The `embed` block is admin only. |
| 404 `site_not_found`, `not_found`, `post_not_found`, `post_locale_not_found`, `file_not_found`, `term_not_found`, `author_not_found`, `revision_not_found` | Missing, or another site. |
| 409 `draft_conflict`, `site_data_conflict` | Someone saved since your `draftRev` / `rev`: reload and re-apply. |
| 409 `slug_taken`, `slug_in_trash`, `media_in_use`, `folder_not_empty`, `post_type_not_in_code`, `nothing_to_discard`, `discard_scheduled`, `post_published` (unpublish every locale before deleting) | Conflict; `data` says what. `slug_in_trash`: a post or language in the trash still holds the address; choose another slug, or ask the user to restore or delete that item in the portal. `media_in_use` can also come from something in the trash. |
| 410 `share_link_gone` | An expired or stopped share link: make a new one. |
| 413 | Upload too large. |
| 429 `site_token_attempts` | Too many wrong tokens. |
| 502 `products_unavailable`, 503 `biz_not_configured` | The product picker cannot answer now. |

## Not allowed (403 `site_token_forbidden`, or 404 in another workspace)

`/v1/me`, `/v1/workspaces`, workspace `session`, `audit`, the site list, `customers...` (the people who wrote through the website's forms), `PATCH $SITE {"leadEmail"}`, `product-channel`, `products...` screens (product reads are the picker only), `$SITE/trash/...` (list, restore, delete forever). Creating a site and replacing its token have no route: only LaPage does it. Locales: only the website's code sets them (403 `locales_from_code`).

## Settings

- `GET $SITE`: `{id,name,websiteUrl,leadEmail (always "" for the token),defaultLocale,locales,fallback,timezone,status,revalidate,hiddenLocales,manifest,tokenChange}`. `?for=editor` pulls the website's config first.
- `PATCH $SITE` `{"name","timezone"}` only (`leadEmail`: 403 `site_token_forbidden`; `websiteUrl`: 403 `website_url_from_code`; locale fields: 403 `locales_from_code`).
- `GET $SITE/token`: token details, never the secret.
- `POST $SITE/manifest/reload`: `{outcome: applied|unchanged|failed|not_supported, manifest}`. Rarely needed: post create, locale save, post PATCH and duplicate pull the website's config first by themselves (at most 3 s; a failed pull never fails the write).

## Home and speed

- `GET $SITE/home`: `leads` (`{days,total,customers,waiting}`, last 30 days, counts only), `posts` (drafts and scheduled), `revalidate` (`state`: `not_configured|never|ok|failing`), `brokenLinks`, `vitals`. A part that failed is `{"error":{...}}`; the answer is still 200.
- `GET $SITE/vitals?from=YYYY-MM-DD&to=YYYY-MM-DD&device=all|mobile|desktop`: real visitors' LCP, INP, CLS. A metric with fewer than 50 samples is `insufficient` with null values: say so, never guess.

## Types

- `GET $SITE/post-types`, `GET $SITE/post-types/{key}`: `{key,route,hasCategories,hasTags,names,inCode,fields}`. `fields` are the ones this type's posts have: `{key,type,localized,required,options,...}`. Types: `text`, `textarea`, `number`, `boolean`, `select` (one of `options[].value`), `url`, `media` (asset id), `media_list` (asset ids).
- `GET $SITE/block-types`: `{key,name,fields:[{key,type,required,...}],adminOnly}`. Keys: `rich_text` (`body` markdown), `image` (`image` as `{"assetId":"<id>"}`, `caption`), `gallery` (`images`, a list of the same), `video_embed` (`url`), `cta` (`heading`,`text`,`buttonLabel`,`buttonUrl`), `faq` (`items:[{question,answer}]`), `product_grid` (`productIds` or `category`), `product_feature` (`productId`), `app` (`app`,`props`), `embed` (admin only).

## Posts

Post: `{id,postType,heroImageId,galleryIds,freeform,categoryIds,tagIds,authorIds,order,locales:{<loc>:{title,slug,path,excerpt,fields,freeform,blocks,seo,status,hasSharedChanges,draftRev,publishAt,unpublishAt,publishedAt,render,...}}}`. `status`: `draft|scheduled|published`. Block: `{id,type,data}` (unique ids, e.g. `b1`).

- **Hero image** (`heroImageId`, asset id or `null`) and **gallery** (`galleryIds`, asset ids in display order, at most 200) are shared by every locale; alt text is per locale on the media file. They are independent: a gallery may hold the hero too, so change only the one you were asked to.
- **`fields`:** send only the keys you change; `null` clears one. A field with `localized: true` has a value per locale; any other is shared by all. Every type also has `subtitle` (localized) and `featured` (shared).
- **`freeform`:** JSON no field declares, for the website's code (e.g. `{"pageStyle":"wide"}`), any JSON values, at most 64 KB. In the `PUT`, `freeform` is this locale's and `sharedFreeform` every locale's; the site sees both merged, the locale's keys winning. Each replaces its whole object. A key a field declares is 422 `declared_field`: use `fields`. It is drafted and published with the post. `metadata` in answers is the old name for both together: ignore it.
- **`hasSharedChanges`:** a shared part differs from the live site. Publishing any locale puts shared parts live in all published locales.

| Call | Notes |
| --- | --- |
| `GET $SITE/posts?postType=&locale=&status=draft\|scheduled\|published\|review&q=&categoryId=&tagId=&authorId=&cursor=&limit=` | `{items,nextCursor}` |
| `GET $SITE/posts/counts`, `GET $SITE/posts/{id}` | |
| `POST $SITE/posts` `{"postType","locale","title","slug":""}` | 201, new draft |
| `PUT $SITE/posts/{id}/locales/{loc}` `{draftRev,title,slug,excerpt,heroImageId,galleryIds,fields,freeform,sharedFreeform,blocks,seo:{title,description,imageId,canonical,noindex},copyFrom,publishAt}` | Save a draft; left-out keys keep their value; `blocks`/`seo` replace whole. Translate = this call on another locale (`copyFrom` starts from a locale). |
| `PATCH $SITE/posts/{id}` `{categoryIds,tagIds,authorIds,order}` | Shared parts |
| `POST .../locales/{loc}/submit` | Ask for review |
| `POST .../locales/{loc}/schedule` `{"publishAt":"RFC3339","unpublishAt":null}` | Goes live later |
| `POST .../locales/{loc}/publish` | Live now. Only when the user asked. A changed slug redirects the old address (`redirect:{from,to}`). |
| `POST .../locales/{loc}/unpublish` | Off the site, draft stays; the old address redirects to the list page |
| `POST .../locales/{loc}/discard` | Drop unpublished edits: a published locale resets to its published version (scheduled update cancelled); a never-published locale goes to the trash for 30 days (the whole post if it was the only one). 409 when there is nothing to discard or the draft is scheduled. Ask the user first. |
| `GET .../locales/{loc}/revisions`, `GET .../revisions/{rev}`, `POST .../revisions/{rev}/restore` | Restore makes a draft, does not publish |
| `POST $SITE/posts/{id}/duplicate` | 201 |
| `POST .../locales/{loc}/share-link` | `{url,expiresAt}`: opens for anyone for 3 days, this draft only. Use it for reviews. `DELETE $SITE/posts/{id}/share-links` stops every link of the post. |
| `POST .../locales/{loc}/preview-url` | `{url,expiresAt}`: the draft on the website, 10 minutes. It shows every draft, so only for people of the site. |
| `DELETE $SITE/posts/{id}/locales/{loc}` | To the trash for 30 days; only people restore it, as a draft. Unpublish it first; the only locale cannot be removed alone (delete the post) |
| `DELETE $SITE/posts/{id}` | 204, to the trash for 30 days; only people restore. Deleting a term, author or file it used makes the restore inexact. |

## Terms and authors

- `GET|POST $SITE/terms` (`?kind=category|tag&postType=`), `GET|PATCH|DELETE $SITE/terms/{id}`. Create: `{"kind","postType","parentId","order","freeform","locales":{"vi":{"name","slug","description","freeform"}}}`. `order` (categories only) sets their place in lists.
- `GET|POST $SITE/authors`, `GET|PATCH|DELETE $SITE/authors/{id}`. Create: `{"avatarId","freeform","locales":{"vi":{"name","slug","title","bio","freeform"}}}`. Terms and authors delete at once.

## Site data (menus, redirects, page copy)

- `GET $SITE/site-data` (summary), `.../site-data/config`, `.../site-data/{loc}` (merged data and schema: read it to find the menu section), `.../site-data/overrides/{loc}`, `.../site-data/{loc}/broken-links`.
- `PATCH $SITE/site-data/overrides/{loc}` `{"data":{merge patch},"rev":N}`: objects merge, `null` removes an override, other values (arrays too) replace. Redirects: `{"data":{"redirects":[{"from":"/old","to":"/new","status":301}]}}`, the array replaces the old one (read it first); `status` 301/302/307/308. A phone number: `{"data":{"site":{"business":{"phone":"..."}}},"rev":N}`; the names differ per site, so read `.../site-data/{loc}` first. Changes are live, with no draft.

## Media

- `GET|POST $SITE/media/folders`, `PATCH|DELETE .../folders/{id}`.
- `GET $SITE/media/assets?folderId=&root=true&q=&kind=image|file&cursor=&limit=`.
- `POST $SITE/media/assets`: multipart, `file` parts (max 20) and optional `folderId`; 201 with assets (`id,url,variants,status`).
- `PATCH .../assets/{id}` `{"filename","folderId","focalPoint":{"x","y"},"locales":{"vi":{"alt","caption"}}}`; `POST .../assets/move` `{"ids","folderId"}`; `GET .../assets/{id}/usage`; `GET .../storage`.
- `DELETE .../assets/{id}`: 204, to the trash for 30 days (its URL keeps working until the purge); 409 `media_in_use` if a post uses it.

```sh
curl -sS -X POST -H "Authorization: Bearer $LPW_TOKEN" -H "X-LPW-Actor: my-agent" -F "file=@./hero.jpg" "$API$SITE/media/assets"
```

## Product picker

`GET $SITE/products/picker?q=&category=&ids=&cursor=&limit=&sort=&locale=` and `GET $SITE/products/picker/categories?locale=`: for `product_grid` / `product_feature` blocks. Only products published on this site.
