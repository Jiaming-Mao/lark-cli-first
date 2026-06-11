---
name: lark-cli-first
description: Prefer Lark CLI for all Feishu/Lark work. Use this skill whenever the user mentions 飞书, Lark, Feishu, larkoffice.com, feishu.cn, docx, wiki, 云文档, 多维表格/Base links, document fetching, Lark docs/wiki reading, or asks to inspect or summarize content from Lark/Feishu. Use it before browser, web scraping, Computer Use, or app UI automation unless the user explicitly asks for UI interaction.
---

# Lark CLI First

## Rule

When a task involves Lark/Feishu documents, wiki pages, Base links, Drive files, or `larkoffice.com` / `feishu.cn` URLs, use `lark-cli` first.

Do not start with browser automation, `web.open`, Computer Use, or app UI automation for document reading. Use those only when the user explicitly asks to operate the UI or when `lark-cli` cannot cover the task.

## CLI Invocation

Prefer an installed binary when available:

```bash
lark-cli docs +fetch --doc "<url-or-token>" --as user --format json
```

If `lark-cli` is not in `PATH`, use the npm package directly:

```bash
npx --yes @larksuite/cli docs +fetch --doc "<url-or-token>" --as user --format json
```

If a command shape is uncertain, check help before guessing:

```bash
npx --yes @larksuite/cli docs +fetch --help
npx --yes @larksuite/cli wiki --help
npx --yes @larksuite/cli base --help
npx --yes @larksuite/cli drive --help
```

## Common Tasks

Fetch a docx or wiki page:

```bash
npx --yes @larksuite/cli docs +fetch --doc "<docx-or-wiki-url>" --as user --format json
```

Extract only title and markdown:

```bash
npx --yes @larksuite/cli docs +fetch --doc "<url>" --as user --format json --jq '.data.title, .data.markdown'
```

Search Lark docs/wiki:

```bash
npx --yes @larksuite/cli docs +search --query "<keywords>" --as user --format json
```

Inspect Base-related capabilities before acting:

```bash
npx --yes @larksuite/cli base --help
npx --yes @larksuite/cli schema base --format pretty
```

## Output Handling

For long documents, save or summarize the JSON/markdown locally under the current workspace when it helps follow-up work. Do not paste huge raw JSON into chat unless the user asks for it.

When the CLI returns media or whiteboard placeholders in markdown, fetch those through Lark CLI subcommands when the visual content matters. Start by checking:

```bash
npx --yes @larksuite/cli docs +media-download --help
npx --yes @larksuite/cli whiteboard --help
```

## Failure Handling

If `lark-cli` fails because auth, profile, or network is missing, report the exact command and the short error. Then either run `npx --yes @larksuite/cli doctor` or ask the user for the missing permission/profile detail.

Do not silently fall back to browser scraping for private Lark content after an auth failure.
