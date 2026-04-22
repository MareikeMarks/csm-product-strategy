# Install

## Option A — Qlaw (recommended)

Qlaw is at https://qlaw.quick.shopify.io/. Sign in with your Shopify Google account.

In Qlaw, drop the three skill files into your Virtual File System at these exact paths:

```
/skills/product-strategy/SKILL.md
/skills/product-strategy/references/queries.md
/skills/product-strategy/references/sources.md
```

How to get the files in:

1. Open `/files` in Qlaw (type `/files` in chat or use the file browser).
2. Navigate to `/skills/`, create a folder called `product-strategy`.
3. Copy the contents of each file from this repo and paste into Qlaw (or use `fs_write` via chat: "save this content to /skills/product-strategy/SKILL.md" and paste).
4. Repeat for `references/queries.md` and `references/sources.md`.

Then run:

```
/product-strategy
```

First run will prompt for BigQuery, Google Calendar, and Google Drive access. Approve each.

## Option B — Claude

Works in Claude Code (terminal) and Claude.ai projects. You need three things:

1. **BigQuery access** via MCP server or local `bq` CLI.
2. **Google Calendar and Drive access** via MCP.
3. **The skill content** loaded as system prompt or project instructions.

### Claude Code (terminal)

Clone this repo and add to your `CLAUDE.md`:

```markdown
# Instructions
[paste the content of skills/product-strategy/SKILL.md here]

## Reference: BigQuery queries
[paste skills/product-strategy/references/queries.md]

## Reference: Sources
[paste skills/product-strategy/references/sources.md]
```

Ensure your Claude Code session has the BigQuery and Google MCP servers enabled.

### Claude.ai project

Create a new project. Upload all three files to project knowledge. Set the system prompt to reference `SKILL.md` as the primary instructions.

Note: Claude.ai doesn't have native BigQuery or Google Calendar access. You'll need Anthropic's MCP setup or to feed data in manually.

## Updating

This repo is the source of truth. When the skill changes, re-copy the files into your Qlaw VFS or re-sync your Claude project knowledge.
