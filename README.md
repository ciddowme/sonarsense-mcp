# Sonarsense Assistant Remote MCP Server

Connect AI coding agents, chat clients, and local Markdown vaults to your finished meetings in **Sonarsense Assistant** (Windows; macOS Apple Silicon coming soon).

- **Website:** [https://sonarsense.app](https://sonarsense.app?ref=mcp)
- **Remote MCP Endpoint:** `https://api.sonarsense.app/api/mcp` (Streamable HTTP, JSON-RPC 2.0)
- **Authentication:** `Authorization: Bearer <YOUR_API_KEY>`
- **Pricing:** Remote MCP and automatic local Markdown export are included on every plan, including Free (90 meeting minutes/month, no credit card required).
- **Privacy & DPA:** [https://sonarsense.app/en/dpa](https://sonarsense.app/en/dpa)

> This public repository contains connection docs, manifests (`server.json`, `gemini-extension.json`), a portable Agent Skill (`SKILL.md`), and a sample Markdown export. It does not contain proprietary Sonarsense application source code.

---

## What Sonarsense Assistant Does

Sonarsense Assistant is a desktop real-time AI meeting assistant for **Windows** (macOS Apple Silicon coming soon) that captures your microphone (`Me`) and system/call audio (`Others`) locally without adding a bot to Zoom, Microsoft Teams, Google Meet, Webex, or Slack Huddles.

After a call ends, you get:
1. **Remote MCP access** at `https://api.sonarsense.app/api/mcp` for Claude, ChatGPT, Gemini, Claude Code, VS Code, Windsurf, Cline, Raycast, JetBrains, and Mistral Le Chat.
2. **Automatic local `.md` export** (default `Documents/Sonarsense`, or any Obsidian / Logseq vault folder) with YAML frontmatter, structured Summary, and speaker-attributed Transcript (`Me` vs `Others`). See [examples/sample-meeting.md](examples/sample-meeting.md).
3. **Outbound webhooks & knowledge base** supporting 10 KB formats (`PDF, DOCX, XLSX, XLS, CSV, TSV, PPTX, TXT, MD, JSON`) and outbound webhooks for Zapier, Make, n8n, Pipedream, and Activepieces.
4. **Built-in Email export** (on paid plans: Start, Pro, Max) for sending structured summaries to any email address, including Email-to-Tool intake addresses.

---

## Step 1: Get Your Personal MCP Key

1. Open **Sonarsense Assistant** on Windows.
2. Go to **Settings -> MCP**.
3. Turn on the **Remote MCP** toggle (OFF by default for safety).
4. Copy your personal API key (format: `ss_mcp_...`).
5. Review the permission toggles:
   - **Meetings & account (read):** always enabled while MCP is active.
   - **Profiles & Knowledge Base (read):** enabled by default (`allow_read_profiles_kb`).
   - **Manage profiles, edit meetings, write KB, delete:** all OFF by default; enable only if you want agents to modify account data.

---

## Step 2: Connect Your AI Client

Replace `YOUR_SONARSENSE_MCP_KEY` with your `ss_mcp_...` key.

### Claude Code

```bash
claude mcp add --transport http sonarsense https://api.sonarsense.app/api/mcp \
  --header "Authorization: Bearer YOUR_SONARSENSE_MCP_KEY"
```

### Generic MCP Client (JSON)

Add to your MCP client's JSON configuration (for Claude, ChatGPT, Gemini, or any Streamable HTTP MCP client):

```json
{
  "mcpServers": {
    "sonarsense": {
      "url": "https://api.sonarsense.app/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SONARSENSE_MCP_KEY"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "sonarsense-mcp-key",
      "description": "Sonarsense MCP API key (Settings -> MCP)",
      "password": true
    }
  ],
  "servers": {
    "sonarsense": {
      "type": "http",
      "url": "https://api.sonarsense.app/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:sonarsense-mcp-key}"
      }
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "sonarsense": {
      "serverUrl": "https://api.sonarsense.app/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SONARSENSE_MCP_KEY"
      }
    }
  }
}
```

### Cline

Open **MCP Servers -> Configure MCP Servers** in Cline and add:

```json
{
  "mcpServers": {
    "sonarsense": {
      "type": "streamableHttp",
      "url": "https://api.sonarsense.app/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SONARSENSE_MCP_KEY"
      }
    }
  }
}
```

### Gemini CLI

Install directly from this repository (configured via [gemini-extension.json](gemini-extension.json)):

```bash
export SONARSENSE_MCP_KEY="YOUR_SONARSENSE_MCP_KEY"
gemini extensions install https://github.com/ciddowme/sonarsense-mcp
```

Or add to `~/.gemini/settings.json` (Gemini CLI uses `httpUrl` for Streamable HTTP):

```json
{
  "mcpServers": {
    "sonarsense": {
      "httpUrl": "https://api.sonarsense.app/api/mcp",
      "headers": {
        "Authorization": "Bearer ${SONARSENSE_MCP_KEY}"
      }
    }
  }
}
```

### Raycast

1. Open **Raycast -> Manage MCP Servers -> Add Server**.
2. Choose **HTTP / Streamable HTTP** and set URL to `https://api.sonarsense.app/api/mcp`.
3. Add header `Authorization` with value `Bearer YOUR_SONARSENSE_MCP_KEY`.

### JetBrains IDEs (AI Assistant / Junie)

1. Open **Settings -> Tools -> AI Assistant -> Model Context Protocol (MCP)**.
2. Click **Add -> As JSON** and paste:

```json
{
  "mcpServers": {
    "sonarsense": {
      "url": "https://api.sonarsense.app/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SONARSENSE_MCP_KEY"
      }
    }
  }
}
```

### Mistral Le Chat

1. Open [chat.mistral.ai](https://chat.mistral.ai) -> **Connectors -> Add Connector -> Custom MCP**.
2. Set Server URL to `https://api.sonarsense.app/api/mcp`.
3. Choose **API Token / Bearer Header** authentication and enter your `ss_mcp_...` key.

---

## Available MCP Tools

| Tool | Permission Scope | What it does |
| --- | --- | --- |
| `list_meetings(limit?)` | Read (default) | List recent finished meetings with id, date, duration, and title |
| `search_meetings(query)` | Read (default) | Case-insensitive substring search in titles and summaries |
| `get_meeting_summary(meeting_id)` | Read (default) | Fetch structured meeting summary |
| `get_meeting_transcript(meeting_id, limit?, offset?)` | Read (default) | Fetch paginated transcript lines (`Me` vs `Others`) |
| `export_meeting_markdown(meeting_id)` | Read (default) | Export full Markdown with YAML frontmatter, summary, and transcript |
| `get_account_info()` | Read (default) | Finished meeting count, enabled MCP permissions, active profile |
| `list_profiles()`, `get_profile(profile_id)` | `allow_read_profiles_kb` (on by default) | Read assistant role profiles, prompts, and summary templates |
| `list_kb_documents(profile_id)`, `get_kb_document(profile_id, doc_id)` | `allow_read_profiles_kb` (on by default) | Read extracted plain text of profile knowledge base documents |
| `create_profile`, `update_profile`, `set_active_profile` | `allow_manage_profiles` (off by default) | Manage custom assistant profiles |
| `update_meeting(meeting_id, title?, summary?)` | `allow_edit` (off by default) | Rename a meeting or update its summary |
| `upsert_kb_document(profile_id, doc_name, text)` | `allow_kb_write` (off by default) | Add or replace a text/Markdown KB document in a profile |
| `delete_meeting`, `delete_profile`, `delete_kb_document` | `allow_delete` (off by default) | Permanently delete records (off by default) |

Disabled optional permissions return JSON-RPC error `-32003`.

---

## Agent Skill (`SKILL.md`)

This repository ships a portable [SKILL.md](SKILL.md) for Claude Code, ChatGPT, Gemini CLI, and Codex. Drop it into your agent's skills folder (for example `.claude/skills/sonarsense-meetings/SKILL.md`) so your agent knows how to query meetings, cite dates and speakers accurately, and pair Sonarsense with other MCP servers.

---

## Example Prompts (Including Multi-MCP Workflows)

Sonarsense ships outbound webhooks (Zapier, Make, n8n, Pipedream, Activepieces) for routing finished calls into Notion, Linear, Jira, Confluence, Slack, and CRMs. You can also run cross-tool workflows directly inside Claude, ChatGPT, or Gemini by pairing **Sonarsense MCP** with the official **Notion**, **Linear**, or **Atlassian (Jira & Confluence)** MCP servers in the same agent session:

1. **Prep before a recurring client call:**
   > "Search my Sonarsense meetings for Acme Logistics. Read the last 3 summaries, pull exact transcript quotes for any pricing or security objections, and give me a 5-bullet prep brief for today's call."

2. **Extract weekly objections across all sales calls:**
   > "List all my finished Sonarsense meetings from the last 7 days, read their summaries, and group every customer objection by theme with meeting dates and exact quotes from the Others speaker."

3. **Verify technical commitments against your repo:**
   > "Check my recent Sonarsense calls about the Q4 pilot, verify every requirement we agreed on for CSV import and SFTP, and flag anything missing in `docs/pilot-spec.md`."

4. **Route Decisions and Action Items into Notion / Linear / Jira / Confluence (via paired official MCP servers):**
   > "Read the summary and action items from my latest Sonarsense meeting with Acme Logistics. Show me the draft list first; once I confirm, create the project summary page in Notion (or Confluence) and open the engineering tasks in Linear (or Jira) using our connected MCP servers."

---

## Webhooks & Email-to-Tool Recipes

Sonarsense supports outbound webhooks for Zapier, Make, n8n, Pipedream, and Activepieces so finished meeting summaries can flow automatically into Notion, Slack, Jira, Linear, Google Sheets, and CRMs.

On paid plans (Start: 10/mo, Pro: 30/mo, Max: 60/mo), Sonarsense Assistant also includes built-in post-call email sending to route summaries via inbound email addresses:

- **Slack:** Enable a channel's built-in email address (Slack paid plans: Channel Settings -> Integrations -> Send emails to this channel) and send your meeting summary straight into the project channel.
- **Trello:** Copy a board's or card's Email-to-Board address (Board Menu -> Email-to-board settings) to turn each call summary into a Trello card.
- **Asana:** Send summaries to `x@mail.asana.com` (My Tasks) or a specific project's inbound email address to create a task with the summary in the description.
- **Todoist:** Forward summaries to a project's unique Todoist email address (`Project menu -> Email tasks to this project`).
- **ClickUp:** Use a List's native Email-to-List address to log meeting notes and action items directly into a sprint or client list.
- **CRMs (HubSpot, Pipedrive, Salesforce):** Send or BCC the summary to your CRM's activity logging address (HubSpot BCC/Forwarding address, Pipedrive Smart Email BCC, or Salesforce Email-to-Salesforce) so call notes attach to the matching contact or deal timeline.

---

## Local Markdown Auto-Export (Obsidian & Logseq)

Enable automatic local export in Sonarsense Assistant settings and point it to a folder inside your Obsidian vault or Logseq graph (default: `Documents/Sonarsense`). Every finished call writes a standard `.md` file (`YYYY-MM-DD_HH-MM_slug.md`) with YAML frontmatter (`id`, `title`, `date`, `duration`, `profile`, `speakers`, `source`), Summary, and Transcript.

See a full realistic example in [examples/sample-meeting.md](examples/sample-meeting.md).

---

## Privacy, Architecture, and Honest Boundaries

- **EU speech-to-text without storing audio:** Real-time speech recognition runs on EU infrastructure with zero audio or video recording storage.
- **Zero Data Retention AI inference:** Live hints and post-call summaries run with Zero Data Retention and no AI model training.
- **GDPR DPA:** Data processor based in Portugal (EU), automatic GDPR DPA available at [https://sonarsense.app/en/dpa](https://sonarsense.app/en/dpa). For the active subprocessor list, see [https://sonarsense.app/en/security](https://sonarsense.app/en/security).
- **What we do NOT claim:** Sonarsense is not a 100% offline/local-inference app, and we do not claim HIPAA/BAA or SOC2 Type II certification.
- **Call consent:** You are responsible for informing call participants and complying with applicable recording/transcription consent laws (such as GDPR or CIPA).

---

## License

MIT License. See [LICENSE](LICENSE).
