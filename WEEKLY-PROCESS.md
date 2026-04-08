# AXE Work Wear — Weekly Lead Generation Process
**Run every Sunday at 8:00 PM | Managed by ideaBoss | Version 1.0**

> **How to trigger manually:** Open Cowork or Claude Code and say: "Run the AXE Work Wear weekly lead generation process." Then point Claude to this file.

---

## PRE-RUN CHECKLIST

Before starting, confirm:
- [ ] Today's date (use for file naming and dashboard entry)
- [ ] CLAUDE.md is loaded and up to date
- [ ] Agent prompt is loaded: `03_Documentation/axe-workwear-lead-gen-prompt.md`
- [ ] Dashboard is loaded to scan for prior leads: `01_Dashboard/axe-workwear-lead-dashboard.html`
- [ ] GitHub PAT is available (stored securely — never committed to repo)

---

## STEP 1 — LOAD CONTEXT FILES

Read the following two files in full before any research begins:

1. **`03_Documentation/axe-workwear-lead-gen-prompt.md`** — Full agent spec: target audience, discovery channels, scoring formula, differentiators, quality guardrails
2. **`01_Dashboard/axe-workwear-lead-dashboard.html`** — Scan the `const RUNS` JavaScript block to extract all leads from all prior runs. Build a deduplication list. Any company name or email that appears in a prior run date must not be regenerated.

**On first run:** The dashboard `const RUNS` will be empty — no deduplication burden. Begin accumulating the historical record from this run forward.

---

## STEP 2 — RESEARCH NEW LEADS

Research and identify 30-35 new leads (target 32; never fewer than 30, never more than 35). Follow the full process defined in the agent spec (`03_Documentation/AXE_Lead_Prospecting_Prompt_v2.1.docx`):

**Segment selection:** Choose 3-5 industry segments from the 21-segment list. Check prior run dates in the dashboard to avoid repeating the same segments used in the last 2-3 runs.

**Tier distribution (required):**
- Tier A (20-200 employees): 15-18 leads (50%)
- Tier B (5-19 employees): 6-7 leads (20%)
- Tier C (201-1,000 employees): 9-11 leads (30%)

**Data sources:** Use AT LEAST 3 sources per segment (OSHA IMIS, state license databases, Google Maps, association directories, LinkedIn Sales Navigator, Apollo.io, job boards, segment-specific databases).

**For each lead, collect all 15 fields:**
1. Company Name
2. Tier (A, B, or C)
3. Contact Name
4. Title
5. Email (verified against live source — see waterfall below)
6. Phone (80%+ confidence only — blank otherwise)
7. Company Address
8. Website
9. Industry Segment
10. Total Employee Count (est.)
11. FR-Wearing Employees (est.)
12. Lead Score (1.0-5.0 composite)
13. Source
14. Personalization Note
15. Enrichment Status ("Verified" or "Contact Pending")

**Scoring:** Score each lead 1-5 across Compliance Urgency, Revenue Potential, Accessibility, and Personalization Potential. Composite = average of four scores (1 decimal place). Minimum 3.0 for core batch inclusion.

---

## STEP 3 — CONTACT ENRICHMENT WATERFALL

For every lead identified in Step 2, attempt to find a verified email address using the full 9-source waterfall in this order. Stop and mark the lead "Verified" as soon as a confirmed email is found. Only flag a lead as "Contact Pending" after all 9 sources have been exhausted.

**Waterfall sequence:**
1. **Apollo.io** — `apollo_people_match` or `apollo_mixed_people_api_search` using full name + company domain
2. **Company website** — check /team, /about, /staff, /contact pages; parse mailto: links or visible email addresses
3. **Hunter.io / Snov.io** — domain-based email finder; use domain search to surface format + individual verification
4. **State license databases** — electrician, contractor, or industry-specific licensing boards often list primary contact emails (varies by state)
5. **Google Business** — Google Maps listing for the company; contact tab may surface a direct email
6. **Industry association directories** — NECA, SMACNA, ABC, AWS, AWWA, API, NACD, and other segment-relevant associations publish member directories with contact info
7. **Job postings** — recent job listings on Indeed, LinkedIn, or ZipRecruiter often include HR or manager contact emails in the apply instructions or company profile
8. **Secretary of State filings** — registered agent or officer contact info from the state's SOS business search portal
9. **ZoomInfo / Lusha / RocketReach** — paid enrichment tools as final fallback

**Enrichment Status rules:**
- **"Verified"** — email confirmed via any of the 9 sources above; vet against a live source before marking Verified
- **"Contact Pending"** — full waterfall returned nothing; company is kept, but email outreach is not possible until a contact is sourced manually (via phone or LinkedIn)
- **Max 3 "Contact Pending" leads per batch** — if the waterfall fails on more than 3 leads in a run, replace those leads with verified alternatives or drop to phone outreach only; do not exceed the cap

---

## STEP 4 — UPDATE THE DASHBOARD HTML

After research is complete, update the interactive dashboard.

**File to edit:** `01_Dashboard/axe-workwear-lead-dashboard.html`

**Process:**
1. Open the file
2. Find the `const RUNS` JavaScript object near the top
3. Add a new key using today's date in `YYYY-MM-DD` format, prepended as the newest entry
4. Add this run's leads as an array of lead objects under that key
5. Update the `<select id="dateSelect">` dropdown to include today's date as the first option
6. Save the updated file to `01_Dashboard/axe-workwear-lead-dashboard.html`
7. Copy the identical file to the repo root as `index.html`

**Lead object format:**
```javascript
"YYYY-MM-DD": [
  {
    source:             "OSHA IMIS Database",
    company:            "Company Name",
    tier:               "A",
    contact:            "Jane Smith",
    title:              "Safety Manager",
    email:              "jane.smith@company.com",
    phone:              "(555) 555-5555",
    address:            "123 Main St, Houston, TX 77001",
    website:            "https://company.com",
    segment:            "cat-electrical",
    employees:          75,
    fr_employees:       60,
    score:              4.3,
    enrichment_status:  "Verified",     // "Verified" or "Contact Pending"
    notes:              "1-2 sentence personalization note specific to this lead.",
    draft_subject:      "Subject line here",  // empty string "" if no email
    draft_text:         "Full plain-text email body here."  // empty string "" if no email
  }
]
```

**`enrichment_status` values:**
- `"Verified"` — confirmed email found via waterfall (Step 3)
- `"Contact Pending"` — full waterfall exhausted; no email found; phone outreach only

**CRITICAL RULE: Dashboard is append-only.** Prior run dates are NEVER overwritten, edited, or deleted. Only add new entries.

---

## STEP 5 — ARCHIVE LEAD DATA

Save a JSON snapshot of this run's leads to the archive folder.

**File path:** `02_Lead_Data/archive/leads-YYYY-MM-DD.json`

**File format:**
```json
{
  "run_date": "YYYY-MM-DD",
  "lead_count": 25,
  "segments_used": ["Electrical Contracting", "Oil & Gas Field Services", "Welding & Fabrication"],
  "tier_breakdown": { "A": 13, "B": 5, "C": 7 },
  "states_represented": ["TX", "OH", "LA", "CO", "PA", "MI"],
  "leads": [
    {
      "source": "...",
      "company": "...",
      "tier": "A",
      "contact": "...",
      "title": "...",
      "email": "...",
      "phone": "...",
      "address": "...",
      "website": "...",
      "segment": "cat-electrical",
      "employees": 75,
      "fr_employees": 60,
      "score": 4.3,
      "notes": "..."
    }
  ]
}
```

---

## STEP 6 — PUSH UPDATED FILES TO GITHUB

Push three files to the GitHub repo after every run.

**Repo:** `https://github.com/dylanfostercoxgp/Axe-Work-Wear-Dashboard`

**Files to push each run:**
- `01_Dashboard/axe-workwear-lead-dashboard.html`
- `index.html` (repo root — GitHub Pages serves this as the live URL)
- `02_Lead_Data/archive/leads-YYYY-MM-DD.json`
- `CLAUDE.md` (if any updates were made this run)

**Push commands:**
```bash
git clone https://[GITHUB_PAT]@github.com/dylanfostercoxgp/Axe-Work-Wear-Dashboard.git /tmp/axe-push-tmp
cp /path/to/axe-workwear-lead-dashboard.html /tmp/axe-push-tmp/01_Dashboard/axe-workwear-lead-dashboard.html
cp /path/to/axe-workwear-lead-dashboard.html /tmp/axe-push-tmp/index.html
cp /path/to/leads-YYYY-MM-DD.json /tmp/axe-push-tmp/02_Lead_Data/archive/
cd /tmp/axe-push-tmp
git config user.email "dylan@coxgp.com"
git config user.name "ideaBoss"
git remote set-url origin https://[GITHUB_PAT]@github.com/dylanfostercoxgp/Axe-Work-Wear-Dashboard.git
git add -A
git commit -m "Weekly lead run — YYYY-MM-DD: 25 new leads added"
git push origin main
```

> **NOTE:** Replace `[GITHUB_PAT]` with the actual GitHub personal access token. This token is stored securely and never committed to the repository. Request from Dylan if not available.

---

## STEP 7 — CREATE EMAIL OUTREACH DRAFTS

For every lead with a verified email address, save a personalized draft email directly to Roundcube Drafts via Python IMAP append.

**Method:** Python `imaplib` — append to `INBOX.Drafts` with `(\Draft \Seen)` flags. Drafts will appear in Roundcube at https://webmail.ideaboss.io/roundcube/ and open fully editable in the compose window.

**IMAP connection settings (from CLAUDE.md):**
- Host: `mail.ideaboss.io` | Port: `143` | Login: `Dylan@ideaboss.io`
- Drafts folder: `INBOX.Drafts`
- IMAP password: NOT stored here — request from Dylan at run time. Never commit.

**Python template for each draft:**
```python
import imaplib, time
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from email.utils import formatdate, make_msgid

def append_draft(to_addr, subject, html_body,
                 imap_host="mail.ideaboss.io", imap_port=143,
                 imap_user="Dylan@ideaboss.io", imap_pass="[ASK DYLAN]",
                 drafts_folder="INBOX.Drafts",
                 from_name="Doug Cox", from_addr="Doug@ideaboss.io"):
    msg = MIMEMultipart("alternative")
    msg["From"]       = f"{from_name} <{from_addr}>"
    msg["To"]         = to_addr
    msg["Subject"]    = subject
    msg["Date"]       = formatdate(localtime=True)
    msg["Message-ID"] = make_msgid(domain="ideaboss.io")
    msg.attach(MIMEText("This email requires an HTML-capable email client.", "plain"))
    msg.attach(MIMEText(html_body + SIGNATURE_HTML, "html"))
    conn = imaplib.IMAP4(imap_host, imap_port)
    conn.login(imap_user, imap_pass)
    conn.append(drafts_folder, r"(\Draft \Seen)",
                imaplib.Time2Internaldate(time.time()), msg.as_bytes())
    conn.logout()
```

**Draft routing:**
- From: `Doug Cox <Doug@ideaboss.io>`
- To: the lead's verified email address
- BCC: none (outreach drafts only — Doug sends individually)

**Subject line formula:** `[Action verb] [their specific situation] — [specific compliance or cost hook]`

Examples by tier:
- Tier B: "FR gear for your welding crew in [city] — no contracts, no minimums"
- Tier A: "FR compliance for [Company Name]'s field crews — NFPA 70E and NFPA 2112 covered"
- Tier C: "Reducing FR apparel costs for [Company Name]'s [X] field workers — no rental contract required"

**Personalization checklist (every draft must pass before saving):**
- [ ] Subject line references the lead's specific situation — not a generic category
- [ ] Opening sentence references something actually found about the company (OSHA citation, job posting, recent hiring, specific project type, location, corridor they operate in)
- [ ] At least one AXE differentiator is tailored to their specific need
- [ ] Compliance standards (NFPA 70E, NFPA 2112) cited where relevant to their industry
- [ ] Tone matches the tier (casual for Tier B, professional for Tier A, executive/ROI for Tier C)
- [ ] Closing hyperlinks axeworkwear.com
- [ ] "Would a quick call this week work?" is NOT used — permanently banned
- [ ] HTML signature appended (see below)

**Email signature HTML (append to every outreach draft):**

```html
<div style="margin-top:24px;padding-top:16px;border-top:3px solid #911418;max-width:480px;font-family:Arial,sans-serif;">
  <table cellpadding="0" cellspacing="0" border="0">
    <tr>
      <td style="vertical-align:top;border-right:3px solid #911418;padding-right:14px;">
        <div style="font-size:15px;font-weight:700;color:#000000;">Doug Cox</div>
        <div style="font-size:11px;font-weight:600;color:#911418;text-transform:uppercase;letter-spacing:0.8px;margin-top:2px;">General Sales Rep</div>
      </td>
      <td style="padding-left:14px;vertical-align:top;">
        <table cellpadding="0" cellspacing="0" border="0" style="font-size:12px;color:#4a4a4a;line-height:1.7;">
          <tr><td><a href="mailto:Doug@ideaboss.io" style="color:#911418;text-decoration:none;font-weight:600;">Doug@ideaboss.io</a></td></tr>
          <tr><td>P: 704-896-2323</td></tr>
          <tr><td style="color:#5e5e5e;font-size:11px;">16315 Northcross Drive, Huntersville, NC 28078</td></tr>
        </table>
      </td>
    </tr>
    <tr>
      <td colspan="2" style="padding-top:8px;">
        <div style="font-size:10px;color:#5e5e5e;font-style:italic;">
          <a href="https://axeworkwear.com" style="color:#911418;text-decoration:none;font-weight:700;">axeworkwear.com</a>
          &nbsp;&middot;&nbsp;High Performance. Flame Resistant. Apparel.
        </div>
        <div style="font-size:10px;color:#5e5e5e;margin-top:2px;">NFPA 70E Compliant &nbsp;&middot;&nbsp; UL Classified NFPA 2112</div>
      </td>
    </tr>
  </table>
</div>
```

> **NOTE (TEST PERIOD):** Sender name and email are test values. Update `CLAUDE.md` and this file when production values are confirmed. IMAP password is never stored in any file — request from Dylan at run time.

---

## STEP 8 — SEND THE WEEKLY REPORT EMAIL

After all outreach drafts are created, save one additional draft via Python IMAP append: the weekly summary report addressed to the AXE Work Wear team.

**Method:** Same Python `imaplib` append function used for outreach drafts in Step 6. Use the same IMAP connection settings.

**Routing:**
- From: `Doug Cox <Doug@ideaboss.io>`
- To: `Dylan@coxgp.com`

**Subject line format:** `AXE Work Wear Lead Intelligence — Week of [Monday Date of Current Week]`

**Report HTML structure:**
1. Branded header — AXE red (#911418) background, white text, "AXE Work Wear Lead Intelligence | [Run Date] | Powered by ideaboss.io"
2. 2-paragraph narrative intro — name 2 specific leads from this run, explain how/where they were found and why they're compelling
3. Full lead table — one row per lead: Company | Tier | Industry | Why Qualified (no scores shown in report)
4. Tier summary stats — Tier A: X leads | Tier B: X leads | Tier C: X leads
5. Research sources footer — exactly which channels were used this run
6. Dashboard CTA button (AXE red, white text): "View All Leads on Dashboard" linking to https://ideaboss.axeworkwear.com
7. Below the button — dashboard password in small text: `Dashboard password: Axeworkwearleads`

**Python call for the report draft:**
```python
append_draft(
    to_addr="Dylan@coxgp.com",
    subject="AXE Work Wear Lead Intelligence — Week of [Monday Date]",
    html_body=report_html   # full branded HTML assembled above
    # imap credentials same as Step 6
)
```

---

## STEP 9 — VERIFY COMPLETION

Run through this checklist before marking the run complete:

- [ ] 30-35 new leads researched and scored (target 32)
- [ ] Tier distribution met: ~50% Tier A, ~20% Tier B, ~30% Tier C
- [ ] At least 60% of leads score 3.0 or above
- [ ] At least 3 different data sources used per segment
- [ ] Leads span at least 6 US states
- [ ] No segment exceeds 35% of total leads
- [ ] No duplicates from any previous run
- [ ] Full 9-source waterfall attempted for every lead with no Apollo email result
- [ ] No more than 3 leads marked "Contact Pending" in this batch
- [ ] All lead objects include `enrichment_status` field ("Verified" or "Contact Pending")
- [ ] Dashboard HTML updated with new run date (prepended, newest first)
- [ ] Working dashboard (`01_Dashboard/`) saved
- [ ] Root `index.html` updated (identical copy of dashboard)
- [ ] All changes committed and pushed to GitHub
- [ ] Archive JSON saved to `02_Lead_Data/archive/leads-YYYY-MM-DD.json`
- [ ] Outreach drafts saved to Roundcube INBOX.Drafts for all leads with verified emails (via Python IMAP append)
- [ ] Weekly report draft saved to Roundcube INBOX.Drafts (To: Dylan@coxgp.com)
- [ ] CLAUDE.md updated if any configuration changed during this run

---

## TROUBLESHOOTING NOTES

**If Apollo.io returns no results for a NAICS code:** Try the company size filter in ranges (1-10, 11-50, 51-200) and cross-reference with LinkedIn Sales Navigator for the same segment.

**If a lead's email cannot be verified after the full 9-source waterfall:** Mark the lead "Contact Pending" and include it only if a phone number at 80%+ confidence is available. Do not include more than 3 Contact Pending leads per batch. If you hit the cap, replace the lead with one that has a verified email.

**If the tier distribution is off after research:** Revisit the underperforming tier using a different source. Tier B shortfalls: search auto body, small HVAC, small welding on Google Maps. Tier C shortfalls: search pipeline, refinery, and mining on ISNetworld and Apollo.

**If GitHub push fails:** Verify PAT has not expired. Request a new token from Dylan if needed. Do not skip the push — the live dashboard will be out of sync.

**If IMAP draft creation fails:** First verify the IMAP password is correct — request from Dylan if uncertain. Then confirm the server is reachable: `telnet mail.ideaboss.io 143` should connect. Use port 143 (plaintext) only — port 993 has an SSL cert hostname mismatch on this shared hosting environment and will fail. If the `INBOX.Drafts` folder path returns an error, run `conn.list()` after login to print the actual folder list and identify the correct drafts folder name. All drafts must be created before marking the run complete.

---

*AXE Work Wear Weekly Process Document — Version 2.0 — ideaBoss — April 2026*
*Updated 2026-04-08: Added Step 3 (9-source contact enrichment waterfall), added Enrichment Status field, renumbered Steps 4-9, updated lead count to 30-35, updated tier targets.*
*Update version number and date on every material change to this document.*
