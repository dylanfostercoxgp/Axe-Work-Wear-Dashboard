# AXE Work Wear — Lead Intelligence Dashboard
**Managed by ideaBoss | Client: AXE Work Wear | Version 1.0 | April 2026**

Live dashboard: [https://ideaboss.axeworkwear.com](https://ideaboss.axeworkwear.com)

---

## What This Is

The ideaBoss Lead Intelligence System for AXE Work Wear is a fully automated, AI-powered weekly lead generation engine. Every Sunday at 8:00 PM it researches, scores, and enriches 25 new B2B sales prospects — businesses in industries legally required to purchase fire-retardant (FR) workwear — and delivers them to the sales team as a live filterable dashboard, personalized email outreach drafts, and a weekly summary report.

## What It Does Each Run

1. **Lead Discovery** — Researches and scores exactly 25 new FR-industry leads from OSHA databases, state contractor registries, LinkedIn, Apollo.io, job boards, and industry association directories. Every lead is tiered (A/B/C), enriched with contact data, and given a compliance-urgency score.
2. **Outreach Drafts** — Saves a personalized draft email for every lead with a verified email address into the sales team's mail system Drafts folder. Drafts are never auto-sent.
3. **Weekly Report** — Delivers a formatted HTML summary email to the AXE Work Wear team with all leads from the current run plus a link to this dashboard.

## Target Market

- **Industries:** Electrical contracting, welding/fabrication, oil & gas field services, pipeline construction, refinery/petrochemical maintenance, utility line work, tree trimming (UVM), foundries, chemical manufacturing, railroad maintenance, wind/solar maintenance, shipyard welding, auto body, boiler maintenance, industrial painting, telecom towers, mining, HVAC, grain elevators, pharmaceutical manufacturing
- **Company Size:** 5-1,000 total employees (hard ceiling — enterprise division handles 3,500+ FR wearers)
- **Geography:** United States, all regions

## Three-Tier Lead Model

| Tier | Size | Weekly % | Avg. Order Value |
|---|---|---|---|
| Tier A — Sweet Spot | 20-200 employees | 50% (12-13 leads) | $5,000-$50,000 |
| Tier B — Quick Wins | 5-19 employees | 20% (5 leads) | $1,500-$5,000 |
| Tier C — Mid-Market | 201-1,000 employees | 30% (7-8 leads) | $25,000-$150,000+ |

## Folder Structure

```
Axe-Work-Wear-Dashboard/
├── index.html                                    # Root dashboard — GitHub Pages serves this
├── WEEKLY-PROCESS.md                             # Run instructions for Claude
├── README.md                                     # This file
├── CLAUDE.md                                     # Live system configuration (update on every change)
├── build_agent_overview.py                       # ReportLab script to regenerate overview PDF
│
├── 01_Dashboard/
│   └── axe-workwear-lead-dashboard.html          # Working copy of dashboard (edit here first)
│
├── 02_Lead_Data/
│   └── archive/
│       └── leads-YYYY-MM-DD.json                 # Weekly lead snapshots (append-only)
│
├── 03_Documentation/
│   ├── axe-workwear-lead-gen-prompt.md           # Full agent spec — the brain
│   └── WEEKLY-PROCESS.md                         # Copy of run instructions
│
└── 04_Reports/
    └── (weekly HTML report archives)
```

## How to Trigger a Manual Run

Open Cowork and say:
> "Run the AXE Work Wear weekly lead generation process."

Then point Claude to `WEEKLY-PROCESS.md`.

## Configuration

All system configuration lives in `CLAUDE.md` at the repo root. Update that file whenever credentials, contacts, schedules, or targeting criteria change.

## GitHub Pages Setup

- Source: root `index.html` on `main` branch
- Custom domain: `ideaboss.axeworkwear.com`
- DNS: CNAME record pointing `ideaboss.axeworkwear.com` to GitHub Pages

---

*ideaBoss Lead Intelligence System — AXE Work Wear — Confidential — April 2026*
