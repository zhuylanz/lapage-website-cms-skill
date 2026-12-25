---
name: lapage-website-cms
description: Manage the content of a LaPage Website CMS site with its site token (LPW_TOKEN). Use when an agent needs to read, draft, translate, edit, schedule or publish posts, categories, tags, authors, media, page texts (phone, address, menus) or redirects on a site built on the LaPage Website CMS (website-api.lapage.vn), or when a site repo has LPW_TOKEN and LPW_API_URL in its env. Replaces lapage-strapi-cms for new sites.
---

# LaPage Website CMS

Operate one site's content through the LaPage Website CMS management API, using the site's own token. This replaces `lapage-strapi-cms` for new sites; use that legacy skill only for old Strapi sites.

The token (`LPW_TOKEN`, sent as `Authorization: Bearer lpw_st_...`) acts as an editor on its own site and nothing else. Endpoints, bodies and error codes are in [references/api.md](references/api.md).

## Setup

1. Find the site repo's env file (`.env.prod`, `.env.dev`, or the environment). Read only the values `LPW_TOKEN` and `LPW_API_URL`. `LPW_API_URL` is the base URL; when it is unset, use `https://website-api.lapage.vn` (the SDK default). A token works only on the environment that made it, so use the matching pair.
2. Read the token into a shell variable without echoing it, for example `LPW_TOKEN=$(grep '^LPW_TOKEN=' .env.dev | cut -d= -f2-)`. Never `cat` or print the env file.
3. **First call:** `GET $LPW_API_URL/sync/v1/site` with the token answers `{workspaceId, siteId, handle, name, defaultLocale, locales}`.
4. Every management path is `/v1/workspaces/{workspaceId}/sites/{siteId}/...` (`$SITE` below).

**No token yet?** A workspace owner or admin copies it in the CMS portal: Settings, section "Site token" ("Cài đặt" → "Mã website" in Vietnamese), button Copy ("Chép"). It can be copied again at any time. Ask the user to save it in the environment or a private file, not to paste it into the chat. **Never tell them to change the token ("Đổi mã") to connect an agent:** the website uses the same token, so after a change it loses the CMS (new content stops showing, the contact form stops) until LaPage updates the website.

## Rules

- **Draft first.** Create and edit drafts. Publish (`publish`, or a `schedule` that goes live) only when the user asks for it, naming the post and locales. Never publish as a side effect of an edit.
- **Keep the other language intact.** Saving a locale changes only that locale; still read the post first, send only the keys you change, send the `draftRev` you read, and never touch a locale you were not asked to change. `blocks` and `seo` replace whole when sent, so send the full array. On 409 `draft_conflict`, reload and re-apply; do not overwrite.
- **Never print the token.** Do not echo it, log it, put it in a URL, a commit, memory or a report. Mask it in any output (`lpw_st_****`). No real token in examples.
- **Set `X-LPW-Actor`** to your agent's name (for example `claude-code` or `lp-main`) on every request, so the activity log shows who acted.
- **Locales come only from the website's code.** Never try to add, remove or reorder locales (`locales`, `defaultLocale`, `fallback`): the API answers 403 `locales_from_code`. If the user wants a new language, tell them it needs LaPage to update the site's code.
- **The website's address comes from its code.** Nobody can change `websiteUrl`, not even in the portal (403 `website_url_from_code`): the website announces it when its server starts. A wrong address needs LaPage to fix the site's code.
- **Shared parts reach every language.** A post's hero image, gallery, shared fields and shared freeform are one for all languages. Publishing any one locale puts them live in every published locale (never its unfinished text): say so when you ask for the yes.
- **Fields first, freeform for the rest.** Set declared values through `fields`. `freeform` (shared: `sharedFreeform`) is JSON that only the website's code understands, such as a page style: set a key there only when the site's code reads it or the user names it. It replaces the whole object, so read it, change your key and send all of it back. Everything in it is public: no emails, phone numbers or notes unless the user wants them on the site.
- **No people actions.** Never try the address that receives form leads (`leadEmail`), the customers who wrote through the website, members, the Products screen, the trash or `/v1/me`: the token is refused. Its product reads are the block picker only (`products/picker`). If one is needed, tell the user to do it in the portal. Creating a website and replacing its token are done only by LaPage: tell the user to message LaPage. Never send a session cookie with the token (400 `credentials_mixed`). Do not use the `embed` block (admin only).
- **Deletes go to the trash.** A post, one language of a post, or a file is hidden for 30 days when deleted, by you or by a person, then purged. A restored language comes back as a draft. After deleting, tell the user they can restore it from the portal within 30 days (you cannot). Terms, authors and folders are deleted at once, so confirm those with the user first; deleting one that a trashed post used makes that post's restore come back without it. A trashed file stays reachable at its URL until the purge. Confirm the target before any delete.
- **Vietnamese content:** write natural, native Vietnamese (use a `vietnamese-writing` skill if you have one) for every Vietnamese title, excerpt, block, SEO text, alt text and menu label. English and other locales get a real translation, not a copy.
- **Page texts are site data.** The phone number, address, menus and page texts live there: read `site-data/{locale}` for the site's own names, then patch only the keys you change, per locale. There is no draft step: the change goes live, so show the user the old and new text and get a yes first. `null` puts the website's original text back.
- **The contact form's fields come from the website's code.** Adding or removing one needs LaPage. Each lead is emailed and kept under Customers ("Khách hàng") in the portal, for editors and up. It is personal data, so the token cannot read it; `home` gives counts only.
- **Failed tokens are limited:** 10 wrong tokens in 5 minutes gets 429 for 5 minutes. On a 401 `site_token_invalid`, stop and check the token instead of retrying.

## Workflow

0. **Find the site:** `GET /sync/v1/site` for `workspaceId` and `siteId`.
1. **Read the site:** `GET $SITE?for=editor` (locales, default locale, status, with the config pulled fresh from the website), `home` (lead counts, drafts, broken links), `post-types`, `block-types`, `posts/counts`, `terms`, `authors`. Writes (post create, locale save, post PATCH, duplicate) pull the website's config first by themselves, so no reload is needed after a code change.
2. **Create a draft:** `POST $SITE/posts`, then `PUT $SITE/posts/{id}/locales/{locale}` with title, excerpt, blocks and `seo` (title and description). Upload images first (`media/assets`), set `alt` per locale, and use the asset ids in blocks. Set `heroImageId`, `galleryIds` and the type's `fields` (year, location…, listed in `post-types`) in the same `PUT`. Set categories, tags and authors with `PATCH $SITE/posts/{id}`. Check `render` warnings.
3. **Translate:** one `PUT .../locales/{other}` per other site locale, optionally `"copyFrom"` the main locale to start from its blocks, then replace the text.
4. **Preview and ask:** `POST .../locales/{locale}/share-link` gives a link anyone can open for 3 days (the CMS's own rendering); `preview-url` shows the draft on the website itself for 10 minutes (400 `website_url_missing` until the website has connected). In the portal the preview is the CMS's rendering, with a button to the website when it accepts the link. Give the user the link, and ask before publishing.
5. **Publish only on a clear yes:** `POST .../locales/{locale}/publish` for the named locales (or `schedule`). Report exactly what went live, and any `redirect` in the answer (a changed address redirects by itself).
6. **Report:** list post ids, locales, statuses and preview links. Never include the token.

## Errors

Answers are JSend: `{"status":"success","data":...}` or `{"status":"error","message":...,"code":...}`. Branch on the HTTP status and `code`, not on `message` (Vietnamese text). The common codes are in the reference.
