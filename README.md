# LaPage Website CMS skill

An agent skill for managing the content of a website built on the
[LaPage](https://lapage.vn) Website CMS. It lets an AI agent (Claude Code,
Codex, or any agent that reads `SKILL.md` skills) read, draft, translate,
schedule and publish posts, categories, tags, authors and media, and change
page texts (phone, address, menus) and redirects, on one site.

## How it works

Each site has a **site token** (`lpw_st_...`). The token acts as an editor on
its own site and nothing else: it cannot manage people, billing, other sites
or the token itself.

Put two values in the site's environment:

```sh
LPW_TOKEN=lpw_st_...                         # CMS portal: Settings → Site token → Copy
LPW_API_URL=https://website-api.lapage.vn    # optional; this is the default
```

A workspace owner or admin can copy the token at any time. In the Vietnamese
portal it is "Cài đặt" → "Mã website" → "Chép". **Do not change the token
("Đổi mã") to connect an agent:** the website uses the same one and would lose
its content and contact form until LaPage updates it.

The agent reads them from the environment, sends the token as
`Authorization: Bearer $LPW_TOKEN`, and drafts by default. It publishes only
when you ask.

## Install

Copy this folder into your agent's skills directory, for example:

```sh
git clone https://github.com/zhuylanz/lapage-website-cms-skill \
  ~/.claude/skills/lapage-website-cms
```

For Codex, use `~/.agents/skills/lapage-website-cms` instead. Start a new
session, then ask, for example:

- "Viết bản nháp bài blog về công trình mới, tiếng Việt và tiếng Anh, rồi gửi mình link xem trước."
- "Đổi số điện thoại trên website thành 0900 000 000, cho mình xem trước khi lưu."
- "Thêm 5 ảnh này vào dự án X và viết mô tả ảnh."
- "Dịch bài Y sang tiếng Anh, để bản nháp."
- "Tháng này website có bao nhiêu khách để lại thông tin?"

## Files

- `SKILL.md`: when to use the skill and the rules the agent follows.
- `references/api.md`: endpoints, request bodies and error codes.
- `agents/openai.yaml`: metadata for Codex.

## Security

Keep the token in your environment or a secrets manager, never in code or
chat. If it leaks, tell LaPage first, then change it in the portal. "Rotate"
("Đổi mã") keeps the old token working for 24 hours; "Rotate, stop the old
one now" ("Đổi mã, ngừng mã cũ ngay") ends it at once. Either way the website
needs the new token from LaPage.
