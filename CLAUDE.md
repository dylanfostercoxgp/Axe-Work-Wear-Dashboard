# AXE Work Wear — ideaBoss Lead Intelligence System
## CLAUDE Configuration File
**Managed by:** ideaBoss | **Client:** AXE Work Wear | **Version:** 1.1 | **April 2026**
**Last Updated:** 2026-04-08

> This file is the live configuration reference for the AXE Work Wear Lead Intelligence System. Update this file every time a setting, credential, process, or configuration changes. Claude reads this file at the start of every session to orient itself.

---

## SYSTEM IDENTITY

- **Client Name:** AXE Work Wear
- **Client Slug:** axe-workwear
- **Product:** AXE Workwear FR — High Performance Flame Resistant Apparel
- **Website:** https://axeworkwear.com
- **Client Contact Email:** cs@wohali.us
- **Client Phone:** 918-343-3800
- **System Name:** ideaBoss Lead Intelligence System
- **System Version:** 1.0
- **Build Date:** 2026-04-07

---

## FILE PATHS

| File | Path |
|---|---|
| This config file | `CLAUDE.md` (repo root) |
| Agent prompt (brain) | `03_Documentation/AXE_Lead_Prospecting_Prompt_v2.1.docx` |
| Weekly process doc | `WEEKLY-PROCESS.md` |
| Dashboard (working copy) | `01_Dashboard/axe-workwear-lead-dashboard.html` |
| Dashboard (GitHub Pages root) | `index.html` |
| Lead archive folder | `02_Lead_Data/archive/` |
| Reports folder | `04_Reports/` |
| Style guide reference | `03_Documentation/AXE_Work_Wear_Style_Guide_Reference.md` |

---

## BRAND CONFIGURATION

| Setting | Value |
|---|---|
| Brand Primary Color | `#911418` (AXE Red) |
| Brand Dark Color | `#000000` (AXE Black) |
| Secondary Color | `#5E5E5E` (Steel Gray) |
| Accent Color | `#C37602` (Amber Gold) |
| Body Text Color | `#4A4A4A` (Charcoal) |
| Background Light | `#E2E2E2` (Light Gray) |
| Primary Font | Lato (Google Fonts) |
| Accent Font | Dancing Script (decorative only — never functional UI) |
| Tagline | "High Performance. Flame Resistant. Apparel." |
| Logo File | `wohali-FR-logo.png` |
| Brand Voice | Authoritative, Direct, Trustworthy, Functional |

---

## EMAIL SYSTEM CONFIGURATION

| Setting | Value (Test — Update Before Go-Live) |
|---|---|
| Mail Platform | Webmail / Roundcube — IMAP direct append via Python imaplib |
| IMAP Host | mail.ideaboss.io |
| IMAP Port | 143 (port 993 has SSL cert hostname mismatch — use 143) |
| IMAP Login | Dylan@ideaboss.io |
| Drafts Folder | INBOX.Drafts |
| Draft Method | Python `imaplib.IMAP4.append()` with `(\Draft \Seen)` flags |
| Webmail URL | https://webmail.ideaboss.io/roundcube/ |
| Sender Name | Doug Cox |
| Sender Title | General Sales Rep |
| Sender Email | Doug@ideaboss.io |
| Sender Phone | 704-896-2323 |
| Sender Address | 16315 Northcross Drive, Huntersville, NC 28078 |
| Report To: | Dylan@coxgp.com |
| Report BCC: | rodrick@coxgp.com, Doug@coxgp.com |

> **NOTE:** All email values above are TEST values. Dylan@coxgp.com has confirmed these will be updated to production values before go-live. Update this file and the agent prompt when those values change.
> **CREDENTIAL NOTE:** IMAP password is NOT stored in this file. Retrieve from secure session context or request from Dylan at the start of each run. Never commit credentials to GitHub.

---

## GITHUB & DASHBOARD CONFIGURATION

| Setting | Value |
|---|---|
| GitHub Repo | https://github.com/dylanfostercoxgp/Axe-Work-Wear-Dashboard |
| Live Dashboard URL | https://ideaboss.axeworkwear.com |
| GitHub Pages Source | Root `index.html` on `main` branch |
| DNS CNAME | `ideaboss.axeworkwear.com` → GitHub Pages |
| Git Commit Author Email | dylan@coxgp.com |
| Git Commit Author Name | ideaBoss |

> **[SECRETS NOTE]** GitHub PAT with `repo` scope has been provided by Dylan (2026-04-07). Token is available in session context — never commit the actual token value to the repo. Use inline in git remote URL for push commands.

---

## SCHEDULE

| Setting | Value |
|---|---|
| Run Day | Sunday |
| Run Time | 8:00 PM |
| Frequency | Weekly |
| Manual Trigger | Open Cowork and say: "Run the AXE Work Wear weekly lead generation process" then point Claude to `WEEKLY-PROCESS.md` |

---

## LEAD SYSTEM CONFIGURATION

| Setting | Value |
|---|---|
| Leads Per Run | 30-35 (target 32; never fewer than 30, never more than 35) |
| Tier A (Sweet Spot) | 50% = 15-18 leads | 20-200 employees |
| Tier B (Quick Wins) | 20% = 6-7 leads | 5-19 employees |
| Tier C (Mid-Market) | 30% = 9-11 leads | 201-1,000 employees |
| Hard Employee Ceiling | 1,000 total employees |
| Scoring Scale | 1-5 composite (4 factors averaged) |
| Minimum Core Score | 3 (at least 60% of leads must score 3 or higher) |
| Geography | United States — all regions |
| Priority States | TX, OK, LA, CA, OH, PA, ND, NM, CO, WY, WV, MT, MI, IN, AL, MS, KS |
| Enrichment Status | "Verified" (contact confirmed via any source) or "Contact Pending" (full waterfall returned nothing — company kept, contact TBD via phone/LinkedIn) |
| Max Contact Pending per batch | 3 — remaining leads must have verified email or 80%+ confidence phone |
| Contact Enrichment Waterfall | Apollo.io → Company website → Hunter.io/Snov.io → State license DB → Google Business → Industry association directory → Job postings → Secretary of State filings → ZoomInfo/Lusha/RocketReach |
| Prompt Version | v2.1 (Waterfall Enrichment Update, April 2026) |

---

## INDUSTRY SEGMENTS (21 Total)

1. Electrical Contracting (NAICS 238210)
2. Welding & Fabrication (NAICS 332313, 332710)
3. Oil & Gas Field Services (NAICS 213112)
4. Pipeline Construction & Maintenance (NAICS 237120)
5. Refinery & Petrochemical Maintenance (NAICS 324110, 238990)
6. Municipal Utilities & Electric Cooperatives (NAICS 221111, 221112)
7. Tree Trimming / Utility Vegetation Management (NAICS 561730)
8. Foundries, Smelters & Metal Casting (NAICS 331511, 331512)
9. Chemical Manufacturing (NAICS 325199)
10. Railroad Maintenance (NAICS 482111, 237990)
11. Wind Turbine & Renewable Energy Maintenance (NAICS 238210, 221115)
12. Solar Installation & Maintenance — Commercial/Utility (NAICS 238210)
13. Shipyard Welding (NAICS 336611)
14. Auto Body — Welding Operations (NAICS 811121)
15. Boiler Maintenance Contractors (NAICS 238220)
16. Industrial Painting Contractors (NAICS 238320)
17. Telecom Tower Crews (NAICS 237130)
18. Mining Operations (NAICS 212111, 212299)
19. Commercial/Industrial HVAC (NAICS 238220)
20. Grain Elevators (NAICS 493130)
21. Pharmaceutical Manufacturing (NAICS 325412)

---

## DASHBOARD CATEGORY CSS SLUGS

**Tier:**
- `tier-a` | `tier-b` | `tier-c`

**Industry:**
- `cat-electrical` | `cat-welding` | `cat-oilgas` | `cat-pipeline` | `cat-refinery`
- `cat-utility` | `cat-tree-trimming` | `cat-foundry` | `cat-chemical` | `cat-railroad`
- `cat-wind-solar` | `cat-shipyard` | `cat-autobody` | `cat-boiler` | `cat-industrial-paint`
- `cat-telecom` | `cat-mining` | `cat-hvac` | `cat-grain` | `cat-pharma`

---

## AXE WORK WEAR FR DIFFERENTIATORS

Used in all outreach drafts and lead notes:

| Differentiator | Talking Point |
|---|---|
| Dual-certified compliance | Every garment is NFPA 70E compliant AND UL Classified to NFPA 2112. Most FR vendors cover one standard. AXE covers both. |
| No rental contract | You own the gear. No weekly service fees, no pickup-and-delivery contracts, no route minimums. Order when you need to. |
| FR specialists, not generalists | AXE's entire product line is FR apparel. Grainger stocks 1.5 million SKUs. AXE knows one thing cold. |
| Built for real work | Relaxed fits, purpose-driven designs for maximum mobility. Not dress clothes with a compliance sticker. Workers wear them comfortably all shift. |
| Full kit, one vendor | FR shirts, jackets, jeans & pants, and accessories. One PO, one vendor contact, complete crew kit. |
| Compliance docs ready | UL classification certificates and NFPA compliance documentation available for ISNetworld, Avetta, and Veriforce prequalification. |
| No minimum order size | A 5-person shop orders the same quality gear as a 500-person contractor. No account minimums, no enterprise requirements. |
| Surge-ready supply | Can outfit a crew of temporary workers fast — no managed program setup, no enterprise sales cycle required. |
| Direct pricing | No managed program markups, no rental fees, no service charges. Competitive with regional distributors without sacrificing compliance. |
| OSHA penalty protection | OSHA willful violation fines up to $165,514 per violation. AXE garments provide the documented compliance trail that protects employers during inspections. |

---

## BRAND VOICE RULES (from Style Guide)

**DO:**
- State facts and compliance certifications clearly
- Write in active, direct voice: "AXE garments protect workers against arc flash."
- Use compliance-focused language: cite NFPA 70E and UL NFPA 2112 wherever relevant
- Keep copy straightforward and functional

**NEVER:**
- Use hyperbolic language: "amazing," "revolutionary," "world-class," "best in class"
- Use passive or vague voice: "Protection may be provided..."
- Make safety claims not backed by verified NFPA/UL certifications
- Use "Would a quick call this week work?" (permanently banned — system-wide rule)
- Oversell or exaggerate product capabilities

---

## OUTREACH TONE GUIDE BY TIER

| Tier | Tone | Key Angle |
|---|---|---|
| Tier B (5-19 employees) | Casual, direct, owner-to-owner | Compliance made simple. No contracts. Fast ordering. |
| Tier A (20-200 employees) | Professional but personable | FR specialist, full kit, no rental markups. Safety manager-level credibility. |
| Tier C (201-1,000 employees) | ROI-focused, executive tone | 15-20% cost reduction vs. managed rental programs. Compliance docs ready for prequalification. No long-term contract. |

---

## SCORING FORMULA

Each lead scored 1-5 across 4 criteria. Composite = average (rounded to 1 decimal).

| Criterion | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Compliance Urgency | Marginal FR need | Recommended only | General FR requirement | Strict enforcement industry | OSHA violation on record |
| Revenue Potential | Tier B (5-19 emp) | Tier A 20-99 emp | Tier A 100-200 emp | Tier C 201-500 emp | Tier C 500-1,000 emp |
| Accessibility | Unverified contact | Phone only | Email only | Email + phone | Email + phone + website |
| Personalization Potential | Generic only | Minor angle | Industry angle | Job posting / growth signal | OSHA citation / specific trigger |

**Minimum score for core batch:** 3.0 composite
**At least 60% of leads per run must score 3.0 or higher**

---

## QUALITY GUARDRAILS

1. No fabricated leads — every lead must be real and discoverable
2. Verified email OR phone required — no exceptions
3. Vet every email against a live source (website, LinkedIn, public profile)
4. Hard ceiling: NO companies over 1,000 total employees
5. No Tier distribution violations — must hit 50/20/30 split (A/B/C)
6. No segment domination — no more than 35% from any single industry per run
7. Geography diversity — at least 6 states represented per batch
8. No duplicate leads — all prior leads tracked across all historical runs
9. Dashboard is append-only — prior run dates never overwritten
10. Phone at 80%+ confidence only — blank if uncertain
11. Enterprise exclusions: Asplundh, Davey Tree, Wright Tree, Lewis Tree, any company with 3,500+ FR-wearing employees
12. Competitor exclusions: Cintas, UniFirst, Vestis/Aramark, Tyndale, LAPCO (do not prospect these companies)
13. Tier B personal email domains (Gmail, Yahoo) acceptable for owner-operators under 10 employees
14. No Fortune 500 subsidiaries disguised as small branches

---

## VERSION HISTORY

| Version | Date | Changes |
|---|---|---|
| v1.0 | 2026-04-07 | Initial system build — AXE Work Wear FR configuration. Full FR workwear B2B targeting model implemented with 21 industry segments, 3-tier lead model, and AXE brand styling. |

---

*This file is maintained by ideaBoss. Update after every configuration change, credential update, or system modification.*
*AXE Work Wear Lead Intelligence System — Confidential — ideaBoss — April 2026*
