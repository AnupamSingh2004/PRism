# 🔮 PRism

**Zero-config DevOps platform for full-stack apps. Give it a GitHub repo and cloud credentials — it handles everything else.**

PRism automatically detects your stack, provisions infrastructure, deploys your app, spins up a full preview environment for every pull request, runs your complete pipeline (security scanning, tests, code quality, site analysis), and posts a comprehensive report directly on the PR. Production deployments, PR previews, branch previews, monitoring, cost tracking — all from one tool, self-hosted on your own cloud.

> Think Railway or Render — but self-hosted, full-stack, with security scanning, automated testing, code quality analysis, and monitoring built in. No lock-in. Your cloud, your data, your cost.

---

## Why PRism

| Problem | Without PRism | With PRism |
|---------|--------------|------------|
| Preview environments | Frontend only (Vercel) or nothing | Full-stack: frontend + backend + database |
| CI/CD setup | Hours of GitHub Actions YAML per repo | Zero — auto-generated from your code |
| Code quality | Manual SonarQube setup | Automatic on every PR |
| Security scanning | Separate tools, manual config | Built in, runs on every commit |
| Monitoring | Separate Grafana/Prometheus setup | Auto-configured on first deploy |
| Cost visibility | No idea what dev envs cost | Per-environment cost ticker |
| Self-hosted PaaS | Coolify (no PR previews), Dokku (old) | Full-stack previews + complete pipeline |

---

## What PRism Does

### 1. Connect Once

```
GitHub Repo URL  +  Cloud Credentials  →  PRism handles everything
```

PRism analyzes your repo, detects your stack (React, Node, Python, Go, Postgres, Redis, etc.), and generates all the infrastructure config it needs. You write nothing.

### 2. Three Environment Types

**Production** — deploys from `main`, permanent, never destroyed
```
Frontend: https://myapp.yourdomain.com
Backend:  https://api.myapp.yourdomain.com
```

**PR Preview** — spins up on every PR, destroyed when PR closes
```
Frontend: https://pr-42.myapp.prism.yourdomain.com
Backend:  https://pr-42.api.prism.yourdomain.com
```

**Branch Preview** — optional, deploy any branch to share with designers or stakeholders
```
Frontend: https://feat-auth.myapp.prism.yourdomain.com
Backend:  https://feat-auth.api.prism.yourdomain.com
```

### 3. Full Automatic Pipeline on Every PR

```
Code pushed → PR opened
│
├── 🔒 Security
│     ├── Secret scanning        (Gitleaks)
│     ├── Dependency CVEs        (Trivy)
│     └── Container image scan   (Trivy)
│
├── 🏗️  Build
│     └── Docker images built from auto-generated or existing Dockerfiles
│
├── 🧪 Tests
│     ├── Unit tests             (your existing test suite)
│     ├── Integration tests      (against real DB + services)
│     └── E2E tests              (Playwright, against live preview URL)
│
├── 🚀 Deploy
│     ├── Terraform provisions VM on your cloud
│     ├── Docker Compose / Kubernetes starts all services
│     ├── DNS record created automatically
│     ├── Nginx configured automatically
│     └── SSL certificate issued automatically
│
├── 🔍 Quality
│     ├── SonarQube SAST + code smells + coverage
│     └── Lighthouse performance / SEO / accessibility
│
└── 📊 Full report posted to GitHub PR ↓
```

### 4. GitHub PR Report

Every PR gets this comment automatically:

```
🔮 PRism — PR #42 · myapp

🚀 Preview Environments
   Frontend: https://pr-42.myapp.prism.yourdomain.com ✅
   Backend:  https://pr-42.api.prism.yourdomain.com  ✅
   Deployed in 2m 14s

🔒 Security
   Secrets:      ✅ Clean
   Dependencies: ⚠️ 1 high CVE (lodash 4.17.20)
   Container:    ✅ Clean

🧪 Tests
   Unit:         ✅ 142 passed · 0 failed
   Integration:  ✅ 38 passed · 0 failed
   E2E:          ✅ 24 passed · 0 failed
   Coverage:     78% (+2% vs main)

🔍 Code Quality
   Bugs: 0 · Vulnerabilities: 0 · Code Smells: 3
   Quality Gate: ✅ Passed

⚡ Lighthouse
   Performance: 94 · Accessibility: 89 · SEO: 92 · Best Practices: 95

💰 Cost: ~$0.04/hr · ⏱️ Inactivity TTL: 4h
```

---

## Features

### Deployments
- Auto-detect stack (React, Vue, Next.js, Node, Python, Go, Rust, Java + Postgres, MySQL, MongoDB, Redis)
- Auto-generate Dockerfiles, docker-compose.yml, Kubernetes manifests, Terraform configs, Nginx configs
- Production, PR preview, and branch preview environments
- Separate URLs for frontend and backend per environment
- Automatic SSL (Let's Encrypt wildcard cert)
- Automatic DNS management
- No domain? Falls back to `nip.io` — zero config

### Pipeline
- Security: secret scanning (Gitleaks), dependency CVEs (Trivy), container scanning (Trivy)
- Tests: unit, integration, E2E (Playwright against live preview)
- Code quality: SonarQube SAST, coverage, quality gates
- Site analysis: Lighthouse (performance, SEO, accessibility, best practices)
- Full report posted to GitHub PR as a comment with status checks per stage

### Monitoring
- Metrics: Prometheus + Grafana (pre-built dashboards per detected stack)
- Logs: Loki + Grafana (all containers, searchable)
- Uptime: Uptime Kuma with configurable alerts
- Alerts: Alertmanager → Slack, email, or GitHub issue

### Cost Tracking
- Per-environment cost ticker (static estimate shown immediately)
- Syncs with cloud billing API hourly for actual figures
- Total cost posted on PR when environment is destroyed
- Monthly cost breakdown per project in dashboard

### PR Lifecycle & Inactivity
- Inactivity TTL: default 4h, configurable per repo
- Activity tracked via HTTP requests to the env URL + PR commits/comments
- Warning at 3.5h: "Environment destroyed in 30 min" → Keep Alive button
- On destroy: one-click Rebuild from PR comment, no new commit needed
- Final cost summary posted when environment is destroyed

### Infrastructure
- Docker Compose mode: each environment on a provisioned VM (simple, default)
- Kubernetes mode: each environment as a Namespace on your existing cluster
- Multi-cloud: DigitalOcean (Phase 1), AWS, GCP (Phase 2)
- Update strategies: `rebuild` (fresh VM, clean DB) or `rolling` (in-place, fast)

### Access Control
- Per-environment: public, GitHub OAuth (repo access required), or password
- Set in `prism.yml` (default) or override per-environment in dashboard
- Enforced at Nginx level via oauth2-proxy

### Dashboard
- All projects and environments in one view
- Live log streaming per service
- Metrics and cost per environment
- Pipeline run history
- One-click Rebuild, Destroy, Keep Alive
- Global settings: cloud provider, domain, GitHub App, defaults

---

## Self-Hosting

PRism itself runs as a single Docker Compose stack — one command to get started.

```bash
git clone https://github.com/yourname/prism
cd prism
cp .env.example .env
# Edit .env: GitHub App credentials, cloud credentials, domain
docker compose up -d
```

PRism is now running at `http://your-server:3000`.

The first-run wizard walks you through:
1. Connecting your GitHub App
2. Selecting your cloud provider and adding credentials
3. Configuring your domain (or using the nip.io fallback)
4. Connecting your first repo

**What runs when you `docker compose up`:**

| Service | Purpose |
|---------|---------|
| `prism-server` | API, webhooks, dashboard |
| `prism-worker` | Pipeline execution, Terraform, Docker |
| `postgres` | Environment state, cost data, pipeline history |
| `redis` | Job queue, activity cache |
| `prometheus` | Metrics collection |
| `grafana` | Dashboards (metrics + logs) |
| `loki` | Log aggregation |
| `uptime-kuma` | Uptime monitoring |

---

## Configuration

Add a `prism.yml` to the root of any repo you want PRism to manage:

```yaml
version: 1

# Stack — auto-detected if omitted
stack: auto  # or: node+postgres, python+mysql, go+redis, next.js, etc.

# Infrastructure
infra: auto             # docker-compose or kubernetes
update_strategy: rebuild  # rebuild (clean) or rolling (fast, DB persists)

environments:
  production:
    branch: main
    auto_deploy: true

  preview:
    on: [pr]            # pr, branch, or [pr, branch]
    ttl: 4h             # inactivity timeout (e.g. 2h, 8h, 24h)
    access: private     # public, private (GitHub auth), or password

pipeline:
  security: true
  tests: true
  quality: true
  lighthouse: true
  e2e: true
  e2e_required: false   # promote E2E failures to required check

cloud:
  provider: digitalocean  # digitalocean, aws, gcp
  region: nyc3
  instance_size: small    # small, medium, large

domain:
  base: yourdomain.com
  # no domain? delete this section and nip.io is used automatically

notifications:
  slack_webhook: https://hooks.slack.com/...
  email: team@company.com
```

All fields are optional — PRism uses sensible defaults for everything omitted.

---

## Tech Stack

PRism is built with:

| Layer | Technology |
|-------|-----------|
| Backend API | Go + Gin |
| Job queue | Asynq (Go, Redis-backed) |
| GitHub integration | go-github + GitHub App |
| Database | PostgreSQL + sqlc |
| Cache / queue | Redis |
| Dashboard | React + TypeScript + Tailwind CSS |
| Infrastructure | Terraform (HCL modules per cloud) |
| Containers | Docker Compose / Kubernetes |
| Reverse proxy | Nginx + Let's Encrypt |
| Metrics | Prometheus + Grafana |
| Logs | Loki + Grafana |
| Uptime | Uptime Kuma |
| Security scanning | Trivy + Gitleaks |
| SAST + quality | SonarQube Community Edition |
| E2E testing | Playwright |
| Site analysis | Lighthouse CI |
| Self-hosted deploy | Docker Compose |

---

## Architecture

```
┌──────────────────────────────────────────────────────┐
│                    PRism Host                         │
│                                                       │
│  ┌─────────────────┐    ┌──────────────────────────┐ │
│  │   PRism Server  │    │      PRism Worker         │ │
│  │   (Go + Gin)    │───▶│   (Go, runs pipelines)   │ │
│  │                 │    │                           │ │
│  │ • REST API      │    │ • Terraform apply/destroy │ │
│  │ • GitHub webhook│    │ • Docker Compose / k8s   │ │
│  │ • Dashboard SPA │    │ • DNS record management  │ │
│  │ • Job queue     │    │ • Nginx config reload    │ │
│  │ • Inactivity    │    │ • Pipeline execution     │ │
│  │   cron          │    └──────────────────────────┘ │
│  └─────────────────┘                                 │
│         │                                             │
│  ┌──────┴──────┐  ┌──────────┐  ┌─────────────────┐ │
│  │ PostgreSQL  │  │  Redis   │  │   Monitoring     │ │
│  │ env state   │  │  queue   │  │ Prometheus+Grafana│ │
│  └─────────────┘  └──────────┘  │ Loki+UptimeKuma  │ │
│                                  └─────────────────┘ │
└──────────────────────────────────────────────────────┘
         ▲                          │
         │ webhooks                 │ provisions
         │                          ▼
   ┌───────────────┐      ┌──────────────────────┐
   │  GitHub App   │      │   Cloud Provider     │
   │  (your org)   │      │   DO / AWS / GCP     │
   └───────────────┘      │                      │
                          │  VM or k8s cluster   │
                          │  Your full app runs  │
                          └──────────────────────┘
```

The **Server** handles all stateful concerns: webhooks, API, dashboard, scheduling.
The **Worker** is stateless: pulls jobs, executes pipelines, reports back. Can scale horizontally.

---

## Build Roadmap

PRism is built in phases — each phase ships a usable product.

| Phase | What Ships | Status |
|-------|-----------|--------|
| 1 | GitHub App + stack detection + Docker Compose deploy + production envs (DigitalOcean) | 🔨 Building |
| 2 | PR preview environments + Nginx + DNS + SSL + inactivity TTL | Planned |
| 3 | Security scanning (Trivy + Gitleaks) + unit/integration tests in pipeline | Planned |
| 4 | SonarQube + Lighthouse + full PR report comment | Planned |
| 5 | Monitoring stack (Prometheus + Grafana + Loki + Uptime Kuma) | Planned |
| 6 | Kubernetes support | Planned |
| 7 | AWS + GCP Terraform modules | Planned |
| 8 | E2E tests (Playwright) against live preview environments | Planned |

---

## Comparison

| | PRism | Vercel | Railway | Coolify | Uffizzi |
|--|-------|--------|---------|---------|---------|
| Full-stack previews | ✅ | ❌ frontend only | ✅ | ❌ | ✅ |
| Self-hosted | ✅ | ❌ | ❌ | ✅ | ✅ |
| Multi-cloud | ✅ | ❌ | ❌ | partial | ❌ |
| Security scanning | ✅ | ❌ | ❌ | ❌ | ❌ |
| Automated testing | ✅ | ❌ | ❌ | ❌ | ❌ |
| Code quality (Sonar) | ✅ | ❌ | ❌ | ❌ | ❌ |
| Lighthouse analysis | ✅ | ❌ | ❌ | ❌ | ❌ |
| Monitoring built-in | ✅ | ❌ | ❌ | partial | ❌ |
| Cost tracking | ✅ | ❌ | ❌ | ❌ | ❌ |
| Zero config | ✅ | ✅ | partial | ❌ | ❌ |
| No Kubernetes required | ✅ | ✅ | ✅ | ✅ | ❌ |

