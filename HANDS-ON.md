# Atlas HANDS-ON

Kickoff guide for the next Claude Code session. Read this first, top to bottom, before touching any code.

This project is the Terraform lane promotion + Tier 1 Build #1. See:
- `/home/atif/.claude/projects/-home-atif-projects-portfolio/memory/project_terraform_lane_decision.md` for the lane-decision history
- `/home/atif/.claude/projects/-home-atif-projects-portfolio/memory/project_tier1_plan.md` for the Tier 1 cloud-portable plan

The empty `/home/atif/projects/cloudaudit/` directory was the prior placeholder name for this project; it can be removed at any time.

## Screenshots

When you hit a UI milestone (Terraform module producing real cost JSON, Workers API receiving it, dashboard rendering a cost trend chart, AI savings panel showing real recommendations, etc.), capture a screenshot and save it to `/screenshots/` at the repo root. Use descriptive filenames like `01-cost-trend.png`, `02-anomalies.png`, `03-ai-recommendations.png`, `04-account-detail.png`, `05-terraform-plan.png`.

**Embed every screenshot in README.md** via relative markdown image refs. A public repo with screenshots embedded in the README is a complete portfolio artifact.

## Preflight

Before Phase 1 starts, confirm:

- [ ] Terraform CLI installed (`terraform --version` returns 1.6+)
- [ ] AWS CLI installed and configured with a free-tier account (`aws sts get-caller-identity` returns your account)
- [ ] AWS Cost Explorer API enabled on the AWS account (free for the read patterns Atlas uses)
- [ ] Azure CLI installed and configured (Phase 2): `az account show`
- [ ] DigitalOcean CLI (`doctl`) installed and configured (Phase 3)
- [ ] LocalStack Community Edition running locally for offline AWS-side dev (Docker)
- [ ] Node 22 for the Cloudflare Workers API (Phase 4) and the dashboard (Phase 6)
- [ ] Wrangler CLI logged in (`wrangler whoami`) for the Workers + Pages deploy
- [ ] Neon Postgres connection string in hand (free tier, with `?sslmode=require`)
- [ ] Groq API key in hand (free tier, default model: Llama 3.3 70B Versatile)
- [ ] Optional: Anthropic API key for Claude path (BYO)

## Stack (locked in by the idea memory)

- Terraform (HCL) per-cloud modules under `terraform/aws/`, `terraform/azure/`, `terraform/digitalocean/`
- TypeScript + Cloudflare Workers for the API layer (Phase 4) under `api/`
- Drizzle ORM + PostgreSQL on Neon for cost-report storage and history
- Groq SDK (default) or Anthropic Claude SDK (BYO key) for AI summaries
- Next.js 16 (static export to Cloudflare Pages) for the dashboard under `dashboard/`
- LocalStack Community Edition for offline AWS-side development

## Repo layout

```
atlas/
├── README.md
├── HANDS-ON.md
├── LICENSE (MIT)
├── .gitignore
├── terraform/
│   ├── aws/         (Phase 1)
│   ├── azure/       (Phase 2)
│   └── digitalocean/ (Phase 3)
├── api/             (Cloudflare Workers, Phase 4)
├── dashboard/       (Next.js 16, Phase 6)
└── screenshots/
```

The empty `terraform/aws/`, `terraform/azure/`, `terraform/digitalocean/`, `api/`, and `dashboard/` directories already exist as placeholders; populate them in their respective phases.

## Phase 1 kickoff prompt (paste this into the next Claude session)

```
Build Phase 1 of Atlas: Multi-Cloud Cost Audit with Terraform and AI.

Goal: Terraform module that authenticates to AWS, pulls last-30-days cost data via the Cost Explorer API, and writes normalized JSON output to a known location. By end of phase, `terraform apply` against either a real AWS account or a LocalStack instance produces a normalized cost-report JSON file ready for downstream ingestion.

Stack: Terraform 1.6+ with the AWS provider. LocalStack Community Edition for offline dev. Output is JSON, schema documented inline.

Tasks:

1. Initialize the Terraform module under `terraform/aws/`. Add `versions.tf` pinning Terraform >= 1.6 and AWS provider >= 5.x.

2. Define the AWS provider with optional `endpoints` block to redirect to LocalStack when `var.use_localstack = true`. Default is real AWS.

3. Define input variables: `aws_account_id`, `aws_region` (default us-east-1), `cost_period_days` (default 30), `output_path` (default `./cost-report.json`), `use_localstack` (default false).

4. Use the `aws_ce_cost_and_usage` data source (or `external` data source calling the AWS CLI if Cost Explorer isn't directly representable) to pull last-30-days cost data grouped by service.

5. Use `local_file` resource to write the normalized JSON output. Schema: `{ provider, account_id, period: { start, end }, services: [{ name, monthly_cost_usd }], totals: { monthly_cost_usd } }`.

6. Add a `terraform/aws/README.md` documenting: variables, output schema, how to run against real AWS, how to run against LocalStack.

7. Test against LocalStack first (mock cost data acceptable since LocalStack's Cost Explorer support is partial; document the gap). Then test against real AWS Free Tier if credentials are available.

8. Capture screenshots: 01-terraform-plan.png (terraform plan output), 02-cost-report-json.png (rendered JSON in jq). Save to /screenshots/. Embed in README.md.

9. Commit each logical step. NO Co-Authored-By lines. Imperative messages ("scaffold AWS terraform module", "wire Cost Explorer data source", "add JSON output").

Hard rules:
- README must NOT contain setup, license, ERD, or tech stack sections. Features + phases + screenshots only.
- No clone framing. Atlas is a Multi-Cloud Cost Audit with Terraform and AI Savings Recommendations, not a clone of CloudHealth, Cloudability, or Densify.
- No co-author in commits, ever.

Stop after Phase 1 ships. Phase 2 (Azure module) is a separate session.
```

## Full phase plan

- [ ] **Phase 1: Terraform AWS module + Cost Explorer ingest + LocalStack support**
- [ ] **Phase 2: Terraform Azure module + Cost Management ingest**
- [ ] **Phase 3: Terraform DigitalOcean module + billing ingest**
- [ ] **Phase 4: Cloudflare Workers ingestion API + Postgres persistence**
- [ ] **Phase 5: AI summary engine (Groq/Claude analyzes anomalies, generates recommendations)**
- [ ] **Phase 6: Next.js 16 static-export dashboard on Cloudflare Pages**
- [ ] **Phase 7: Mock-data demo path + screenshots + demo video + architecture diagram**

## Demo data theme

Mock "Acme Inc" with one AWS account, one Azure account, one DO account, plus realistic monthly cost trends, two synthetic anomalies (a runaway EC2 instance, an oversized Postgres DB), and 5 plausible AI recommendations. The demo always works without live provider credentials by toggling a `MOCK=true` env var in the Workers API.

## Free-tier notes

- **AWS Free Tier:** Cost Explorer queries are billed at $0.01 per request beyond a small free allowance. Atlas batches queries to stay within the free allowance for the demo. Document the cost in the README.
- **Azure Free Account:** Cost Management API queries are free.
- **DigitalOcean:** $200 trial credit at signup, plus the billing API is free.
- **LocalStack Community Edition:** free, covers AWS basics. Cost Explorer support is partial; for offline dev use mock JSON.
- **Cloudflare Workers + Pages:** free tier (100K requests/day for Workers, unlimited for Pages).
- **Neon Postgres:** free tier (3GB).
- **Groq:** free tier (Llama 3.3 70B, 30 req/min).

## Known gotchas

- **AWS Cost Explorer permissions** require the `ce:GetCostAndUsage` IAM action. Document this in `terraform/aws/README.md`.
- **Terraform state** for Atlas should NOT be checked into the repo. Use Cloudflare R2 as a free remote backend, or local state with `.gitignore`.
- **LocalStack Cost Explorer** support is partial; expect mock responses to differ from real AWS in shape. Test both paths.
- **Cross-cloud schema normalization** is the trickiest engineering challenge. Pick AWS as the canonical schema and translate Azure + DO into it.
- **Cloudflare Workers cold starts** are negligible but the 10ms CPU cap can be tight for AI calls; queue AI work to a separate Workers route or a queue if it gets close.
- **/usr/bin/node is v12** on this machine and shadows mise on non-interactive shells. Wrangler + Next.js need Node 22; if `node --version` returns v12, prepend mise bin to PATH.

## Hard rules (locked in)

- No co-author lines in any commit. CRITICAL.
- README contains features, phases, and screenshots only. No setup, license, ERD, or tech stack section.
- No clone framing. Describe Atlas as "Multi-Cloud Cost Audit with Terraform and AI", never as a clone of any FinOps tool.
- Screenshots live in `/screenshots/` at the repo root and are embedded in README via relative paths.
- Terraform state must NOT be committed. `.gitignore` includes the state files; verify before any commit.
