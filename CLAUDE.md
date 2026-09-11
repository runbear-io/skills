# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Runbear Skills is a Claude Code plugin collection for external interfaces,
deployment, packaging, and evidence-first AEO audits.

## Architecture

Seven plugins, each self-contained under its own top-level directory:

- **dispatch-http** — Express REST API server (port 3000). Skills: `dispatch` (server), `expose` (Cloudflare tunnel)
- **dispatch-slack** — Slack bot via Socket Mode with streaming (port 3032). Skills: `dispatch` (bot server), `init` (OAuth setup + token rotation)
- **dispatch-discord** — Discord bot with progressive message editing (port 3031). Skills: `dispatch` (bot server), `init` (bot setup)
- **shipyard** — Build tooling. Skills: `bundle` (package skills for distribution, output to `.shipyard/build/`)
- **skill-uploader** — Upload local skills to hosted Runbear Agent SDK agents.
- **runbear** — Deploy projects, connect hosted agents, and manage workspace files.
- **searchd-aeo-audit** — Measure answer-engine visibility and render evidence-first HTML reports.

Plugin manifest: `.claude-plugin/marketplace.json`

## Common Commands

```bash
# Install dependencies for a plugin
cd dispatch-slack/skills/dispatch && npm install

# Run a skill server
npm start -- --port 3032 --cwd /path/to/project

# Docker mode (Slack/Discord)
docker compose up -d
docker compose logs --tail 20
```

CLI flags: `--port <number>`, `--cwd <path>`, `--session-id <id>` (resume prior session)

## Key Patterns

**Agent SDK usage** — All dispatch plugins follow the same pattern: create options with `permissionMode: "bypassPermissions"`, then iterate `for await (const message of query({ prompt, options }))` processing message types (`system`, `assistant`, `tool_result`, `result`).

**Streaming** — HTTP uses SSE (`/api/query/stream`). Slack throttles message updates at 300ms intervals. Discord edits messages progressively (~1/sec) with 2000-char chunking.

**Session management** — Thread-based session tracking via `threadSessions` Map keyed by `channel:thread_ts` (Slack) or channel ID (Discord). Sessions resume across messages in the same thread.

**Token rotation (Slack)** — OAuth refresh tokens stored in `.slack-tokens.json` with 24hr expiry. Auto-refreshes if token expires within 5 minutes. Fallback to direct bot token mode.

**Platform-specific formatting** — Slack converts `**bold**` to `*bold*` (mrkdwn). Discord splits at 2000 chars.

## Skill Structure

Every skill directory contains a `SKILL.md` with frontmatter and execution
instructions. Runtime-backed skills may also contain scripts and package
metadata; portable skills can use deterministic Python scripts, schemas,
references, tests, and static assets.

## Runtime

- Runtime-backed dispatch plugins use Node.js 22 and CommonJS.
- Portable skills declare and validate their own runtime requirements.
- Environment config belongs to the plugin that consumes it.
