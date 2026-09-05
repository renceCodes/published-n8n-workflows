# Published n8n Workflows

Exported n8n workflow definitions, organised by system. Client-facing work is
filed under neutral identifiers (`client-a`, `client-b`, `client-c`) rather than
client names.

## Structure

| Folder | Contents |
| --- | --- |
| `nucleus/core/` | Nucleus dossier build, dispatcher, asset watcher |
| `nucleus/intake/` | Client intake → Notion + Google Doc |
| `nucleus/asset-gate/` | Asset gate, Slack approval, gated scrape, content extraction |
| `nucleus/asset-intelligence/` | Asset transcription & intelligence extraction |
| `nucleus/scraping/` | Platform detection & multi-source scrape |
| `slack-ops-bot/` | Slack ops bot: router + 6 sub-workflows |
| `content-system/` | Slack file watcher, Slack → Drive upload |
| `internal/lead-generation/` | Outbound lead generation |
| `internal/competitor-research/` | Competitor discovery & scraping (v1–v3) |
| `client-a/` | E-commerce daily ad generation |
| `client-b/` | Cost ledger: jobs sync, export, cost intake |
| `client-c/` | Team member onboarding |

## What is in here

Workflows are exported as complete, importable n8n JSON — nodes, connections
and settings. Credentials are **not** included: n8n exports reference
credentials by id and name only, and every referenced credential must exist in
the target instance before a workflow will run.

## What is deliberately excluded

- **Workflows containing hardcoded secrets.** Four exports carried live secret
  material in pinned test data and were withheld pending rotation.
- **Patch fragments and snippets.** Partial node sets used to patch a live
  workflow are not standalone workflows and are not published here.

## Importing

n8n → Workflows → Import from File. Re-map credentials after import, and set
any instance-specific values (webhook secrets, Drive folder ids, Notion
database ids) before activating.
