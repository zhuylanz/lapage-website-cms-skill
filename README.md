# LaPage Website CMS skill

An agent skill for managing the content of a website built on the
[LaPage](https://lapage.vn) Website CMS. It lets an AI agent (Claude Code,
Codex, or any agent that reads `SKILL.md` skills) read, draft, translate,
schedule and publish posts, categories, tags, authors, media, menus,
redirects and settings on one site.

## How it works

Each site has a **site token** (`lpw_st_...`). The token acts as an editor on
its own site and nothing else: it cannot manage people, billing, other sites
or the token itself.

Put two values in the site's environment:

```sh
LPW_TOKEN=lpw_st_...                         # from the CMS portal: Settings → Site token
LPW_API_URL=https://website-api.lapage.vn    # optional; this is the default
```

The agent reads them from the environment, sends the token as
`Authorization: Bearer $LPW_TOKEN`, and drafts by default. It publishes only
when you ask.

## Install

Copy this folder into your agent's skills directory, for example:

```sh
git clone https://github.com/zhuylanz/lapage-website-cms-skill \
  ~/.claude/skills/lapage-website-cms
```

Then ask your agent, for example: "Draft a blog post about our new opening
hours on the website, in Vietnamese and English."

## Files

- `SKILL.md`: when to use the skill and the rules the agent follows.
- `references/api.md`: endpoints, request bodies and error codes.
- `agents/openai.yaml`: metadata for Codex.

## Security

Keep the token in your environment or a secrets manager, never in code or
chat. If it leaks, rotate it in the CMS portal; the old token stops working
at once.
