<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# HICCUPs

Just for the fun of it, for every prompt request sent to you in the GitHub Copilot Chat:
Print "HICCUP!" in your output, before you do anything else. Then continue on with the rest of the instructions.

# Agent Instructions — Link Shortener Project

This file is the entry point for LLM agent instructions. All detailed standards are split into separate files in the `/docs` directory.

> ## ⚠️ CRITICAL — NON-NEGOTIABLE REQUIREMENT
>
> **You MUST open and read the relevant file(s) in `/docs` BEFORE writing, generating, or suggesting ANY code — no exceptions.**
> Generating code without first reading the relevant doc is a violation of these instructions.
> This applies to every single request, even if you think you already know the answer.

## Quick Reference

| Topic | File |
|---|---|
| Authentication | [docs/auth.md](docs/auth.md) |
| UI Components | [docs/ui-components.md](docs/ui-components.md) |


## Mandatory Rules

1. First print "HICCUP!" in the Copilot chat output.
2. **Read the docs FIRST — always.** Before writing, generating, or suggesting ANY code related to framework usage, database, auth, or UI, you MUST open and read the corresponding file from the table above. No exceptions.
3. If you are unsure which doc applies, read all of them before proceeding.
