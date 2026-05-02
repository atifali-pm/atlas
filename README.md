# Atlas: Multi-Cloud Cost Audit with Terraform and AI

Atlas pulls cost data from AWS, Azure, and DigitalOcean, normalizes it into a single ledger, runs anomaly detection, and asks an LLM to summarize what's worth fixing. The Terraform modules at the root of the repo are the load-bearing artifact: each cloud provider has a swappable module, and porting Atlas to a new cloud is a module add, not a rewrite.

## What Atlas does

- Per-cloud Terraform modules for AWS, Azure, and DigitalOcean ingest cost data via each provider's billing API
- Normalizes raw cost reports into a unified schema in PostgreSQL
- Detects anomalies (month-over-month spikes, abandoned resources, oversized instances) with simple rules first, AI second
- Generates an executive summary plus 3-5 specific savings recommendations per account, grounded in the data
- Surfaces it all on a Cloudflare Pages dashboard with cost trend charts, anomaly tables, and AI recommendation panels
- Ships with realistic mock data so the demo always works without provider credentials

## Why Atlas

Cloud cost dashboards are a crowded category, but most are either single-cloud or behind a paywall. Atlas is two things at once: a cloud-portable cost-audit tool that proves the "I can move infra between clouds" pitch, and an AI-augmented FinOps companion that explains what to do about the spend, not just what it is. The Terraform modules are the engineering artifact recruiters and senior buyers care about; the AI summary is the value prop end users care about.

## Phases

- Phase 1: Terraform module for AWS Cost Explorer ingest. Module authenticates to AWS, pulls last-30-days cost data, writes normalized JSON. LocalStack-compatible variant for offline dev.
- Phase 2: Terraform module for Azure Cost Management ingest. Same output schema as AWS.
- Phase 3: Terraform module for DigitalOcean billing ingest. Same output schema.
- Phase 4: Cloudflare Workers ingestion API. Receive normalized JSON, persist to Postgres, surface latest snapshots.
- Phase 5: AI summary engine. Groq or Claude analyzes anomalies and deltas, generates exec summary + 3-5 savings recommendations per account, full audit in `ai_runs`.
- Phase 6: Dashboard. Next.js 16 static export. Account selector, cost trend chart, top services by spend, anomalies table, AI recommendations panel.
- Phase 7: Polish + portfolio capture. Mock-data demo path, screenshots, demo video, architecture diagram.

## Screenshots

![Cost trend across clouds](screenshots/01-cost-trend.png)
![Anomalies table](screenshots/02-anomalies.png)
![AI savings recommendations](screenshots/03-ai-recommendations.png)
![Per-account drill-down](screenshots/04-account-detail.png)
