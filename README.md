# Notizli MCP Server (`ch.notizli/mcp`)

Hosted remote Streamable-HTTP MCP server (`https://notizli.ch/mcp`) connecting **Claude** (and compatible MCP clients) to your Notizli meeting transcripts, structured minutes, and client/project action items.

Built in Zurich, [Notizli](https://notizli.ch) captures Microsoft Teams, Zoom, Google Meet, and Slack huddles from your browser tab or desktop app (macOS and Windows) without a meeting bot joining the call — including when joining another organization's call as a guest, plus in-person meetings. Transcribes **29 languages** (including Swiss German converted into standard German) with speaker names resolved from calendar invitees.

---

## Quick Connect (Claude)

### Option 1: Claude Connector Directory (Fastest)
1. Open the [Notizli listing in Claude's connector directory](https://claude.ai/directory/connectors/notizli).
2. Click **Connect**, sign in to Notizli, and approve access.

### Option 2: Add Manually as a Custom Connector
In Claude, go to **Customize → Connectors → Add custom connector**:
- **Connector URL:** `https://notizli.ch/mcp`
- **OAuth Client ID** *(public PKCE client — leave secret empty)*: `0f1883b5-c4b8-4cb9-9e6b-960216dfe72f`

> **Notes:**
> - Full IT/administrator installation guide: https://notizli.ch/claude
> - Claude web, desktop, and mobile are supported (Claude Code cannot connect yet).
> - If custom connectors are disabled at your workplace, Notizli also syncs per-client markdown context folders directly to **Google Drive** or **OneDrive**: https://notizli.ch/meeting-notes-google-drive-onedrive

---

## Available MCP Tools (11 Tools · All `destructiveHint: false`)

### Read Tools (7)
| Tool | Description |
| :--- | :--- |
| `get_briefing` | Returns recent meetings, overdue and upcoming follow-ups, client-owed items, and status in one call. |
| `list_projects` | Lists client/internal engagements with standing project summaries, meeting counts, and open item counts. |
| `list_meetings` | Finds meetings filtered by `customer_name`, `project_name`, `since`/`until`, or title search. |
| `get_meeting` | Reads full meeting details, minutes, speakers, and transcript for a meeting. |
| `search_transcripts` | Searches full-text across what was said in past meetings. |
| `list_action_items` | Lists follow-up items filtered by project, status, or due date. |
| `list_customers` | Lists customer accounts associated with your meetings. |

### Write Tools (4)
| Tool | Description |
| :--- | :--- |
| `create_action_item` | Creates a new follow-up action item with optional owner and natural-language due date. |
| `update_action_item` | Updates one or more follow-up items (text, owner, due date, or completion status). |
| `name_speaker` | Assigns a real participant name to a diarized speaker in a transcript. |
| `add_meeting_note` | Attaches a note to a specific meeting. |

### Explicitly Not Possible
* Deleting meetings, transcripts, or audio files
* Accessing raw meeting audio
* Reading or modifying any other user's data
* Account or administrative operations
* Outbound messaging or emails of any kind

---

## Example Prompts in Claude
- `"What's on my plate this week?"`
- `"Where are we with Acme?"`
- `"What did Anna say about pricing in our last call?"`
- `"Mark the follow-ups from yesterday's call as done."`

---

## Authentication, Security & Hosting

* **Per-user OAuth 2.1 + PKCE:** No shared API keys. Each user signs in individually to Notizli and can disconnect access anytime from Claude or Notizli.
* **No dynamic third-party registration:** Claude (`claude.ai`) and ChatGPT (`chatgpt.com`) each use a fixed pre-registered client restricted to their own redirect URI.
* **Database-level isolation:** Every request runs under the signed-in user's identity with PostgreSQL row-level security (RLS) enforced at the database layer.
* **Infrastructure & sub-processors:** Application, database, AI minutes, and the built-in assistant (Hans) are hosted on **Infomaniak in Switzerland**; speech-to-text runs on **Deepgram's EU servers** under a DPA with zero AI model training; original audio files are deleted within **24 hours**. Full IT brief: https://notizli.ch/security.

---

## Pricing (CHF) & Links

* **Free:** CHF 0 (10 transcription hours one-off, 10 daily AI credits, no credit card)
* **Pro:** CHF 19/month (up to 20 hours/month, 50 daily AI credits)
* **Business:** CHF 29/month (up to 50 hours/month, 200 daily AI credits)
* Unlimited meeting history storage on every plan: https://notizli.ch/pricing.md

**Resources:**
* Product overview: https://notizli.ch
* Meeting notes for Claude: https://notizli.ch/meeting-notes-for-claude
* Connector security & IT setup: https://notizli.ch/claude
* Security & architecture: https://notizli.ch/security
* Machine-readable product summary: https://notizli.ch/llms.txt
* Support: `hello@notizli.ch`

---

_This repository publishes documentation and the MCP Registry manifest (`server.json`) for Notizli's hosted remote MCP server (`https://notizli.ch/mcp`)._
