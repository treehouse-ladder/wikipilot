---
fetched_at: &id001 2026-12-16
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 41881323f9c1307816eed37841312eb558b00511fbc796873724e8dfba7999d4
sources: []
title: Release v2.1.348 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.348
---

## Excerpts

> Fixed every message failing on newer models behind a gateway or cloud proxy that refuses a new beta header with a 403 naming it (regression in 2.1.347)

> Added `attachments` to the input of `UserPromptSubmit` hooks: the images and documents sent with the prompt, with a file path for each image

> Fixed auto mode blocking steps of a plan that you had just approved in the terminal, VS Code or Claude Desktop's Code tab

> Fixed auto mode refusing Claude's first edit to common project files, such as `package.json`, just because your `PreToolUse` or `PermissionRequest` hooks mention them (regression in 2.1.346)

> Fixed Claude removing passwords and codes from auto memory after you had asked it to remember them, in conversations started on 2.1.341 through 2.1.346

> Fixed plugin marketplace updates deleting your own unpushed changes in the marketplace's folder; they now go to `~/.claude/plugins/.trash` for a while

> Improved `claude -p` and `dontAsk` mode: when a permission rule allows a program but not through `xargs`, Claude now runs the program directly instead of giving up

> Changed auto memory so that `MEMORY.md` is no longer presented to Claude as instructions it must follow exactly; put strict rules in `CLAUDE.md`