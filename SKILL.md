---
name: sonarsense-meetings
description: Query past Sonarsense Assistant meetings, transcripts, summaries, profiles, and knowledge base documents via Remote MCP, then route verified decisions and action items into your workspace or connected tools.
---

# Sonarsense Meetings Agent Skill

Use this skill when the user asks to recall past calls, prepare for an upcoming meeting, audit client objections, cross-check technical commitments against code or specs, or route meeting decisions and action items into Notion, Linear, Jira, Confluence, or local Markdown notes.

## Prerequisites

- Sonarsense Remote MCP server connected at `https://api.sonarsense.app/api/mcp` (Streamable HTTP) with `Authorization: Bearer <SONARSENSE_MCP_KEY>` from **Sonarsense Assistant -> Settings -> MCP** (available on all plans, including Free).
- Remote MCP access is OFF by default in the desktop app. If calls return `401` or `403`, tell the user to enable MCP in **Settings -> MCP** and verify their personal key (`ss_mcp_...`).
- Disabled optional permissions return JSON-RPC error `-32003` (`Permission disabled in Settings -> MCP`). Never ask the user to enable destructive permissions (`allow_delete`) unless they explicitly requested deletion.

## Available MCP Tools

### Always enabled when MCP is on (read-only)
- `list_meetings(limit?)`: List recent finished meetings (`limit` 1..50, default 20) with `id`, `title`, `started_at`, `duration_sec`.
- `search_meetings(query)`: Case-insensitive substring search across meeting titles and summaries.
- `get_meeting_summary(meeting_id)`: Fetch the structured summary for one meeting.
- `get_meeting_transcript(meeting_id, limit?, offset?)`: Fetch transcript lines tagged by channel (`Me` vs `Others`). Paginate using `offset` and `limit` for long calls.
- `export_meeting_markdown(meeting_id)`: Export a complete Markdown document with YAML frontmatter, Summary, and Transcript.
- `get_account_info()`: Check total finished meeting count, active MCP permissions, and active profile summary.

### Enabled by default (`allow_read_profiles_kb`)
- `list_profiles()`: List role profiles, prompt instructions, and summary templates.
- `get_profile(profile_id)`: Read full instructions and note template for a profile.
- `list_kb_documents(profile_id)`: List knowledge base files attached to a profile.
- `get_kb_document(profile_id, doc_id)`: Read extracted plain text of a profile knowledge base document.

### Optional write tools (OFF by default in `Settings -> MCP`)
- `allow_manage_profiles`: `create_profile`, `update_profile`, `set_active_profile`
- `allow_edit`: `update_meeting`
- `allow_kb_write`: `upsert_kb_document`
- `allow_delete`: `delete_meeting`, `delete_profile`, `delete_kb_document`

## Core Workflows

### 1. Pre-call client or project briefing
1. Call `search_meetings(query: "<client or project name>")`. If results are sparse, call `list_meetings(limit: 20)` and scan titles and dates.
2. Call `get_meeting_summary(meeting_id)` for the 2 to 4 most recent relevant calls.
3. Pull `get_meeting_transcript(meeting_id)` only for segments where pricing, deadlines, scope, or technical constraints need exact wording.
4. Output a compact briefing:
   - **Last agreed decisions** (with meeting date and title)
   - **Open action items** (owner, due date if stated, status)
   - **Unresolved questions and risks**
   - **Suggested opening agenda** (3 to 5 bullets)

### 2. Weekly objections and product feedback scan
1. Call `list_meetings(limit: 30)` and filter to the requested date window using `started_at`.
2. Fetch `get_meeting_summary(meeting_id)` for every matching call.
3. Group findings by theme (pricing, security/compliance, missing features, integration blockers, timeline).
4. Quote exact customer statements from `get_meeting_transcript` (`Others` lines) when backing high-impact findings. Never invent counts or percentages.

### 3. Cross-check specs or code against meeting commitments
1. Pull the relevant meeting summaries via `search_meetings` + `get_meeting_summary`.
2. Verify disputed details in `get_meeting_transcript`.
3. Compare the meeting commitments directly against the local repo files or specs.
4. Report exact gaps: what was promised on the call (date + speaker `Me`/`Others`) vs what currently exists in the codebase.

### 4. Route Decisions and Action Items into Notion, Linear, Jira, or Confluence
Sonarsense MCP does not push natively to third-party trackers. Use multi-MCP composition when another official MCP server is connected in the same session:
1. Read meeting context from Sonarsense via `get_meeting_summary` (and `get_meeting_transcript` for ambiguous owners/dates).
2. Present the structured list of proposed items (title, owner, due date, source meeting title and date) to the user for confirmation before creating external records.
3. Call the user's connected Notion, Linear, or Atlassian (Jira / Confluence) MCP tools to create the pages or issues.
4. If no external MCP server is connected, output clean Markdown ready to paste or save via `export_meeting_markdown`.

## Accuracy Rules

- Attribute speakers honestly: transcripts distinguish `Me` (local microphone) and `Others` (system/call audio). Do not guess personal names unless spoken explicitly in the transcript or written in the title/summary.
- Cite the meeting title and date (`started_at`) for every decision, promise, or quote.
- Keep secrets out of outputs: never echo the user's `ss_mcp_...` token.
- Do not fabricate facts that are absent from the summary or transcript; mark missing owners or dates as `Unassigned` or `TBD`.
