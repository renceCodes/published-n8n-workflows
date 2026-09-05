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

## Anonymisation

Client and brand names have been replaced with neutral placeholders throughout,
including inside node parameters, AI prompts and code comments. The n8n instance
host, Supabase project references and sample contact details are placeholders
(`YOUR-INSTANCE.app.n8n.cloud`, `YOUR-PROJECT.supabase.co`, `test@example.com`).
The n8n instance fingerprint (`meta.instanceId`) has been stripped.

Resource identifiers that a workflow needs in order to be intelligible — Google
Sheets ids, Notion page ids, Drive folder ids — are left in place. They are not
credentials, but point at real resources; replace them for your own instance.

## Importing

n8n → Workflows → Import from File. Re-map credentials after import, and set
any instance-specific values (webhook secrets, Drive folder ids, Notion
database ids) before activating.
