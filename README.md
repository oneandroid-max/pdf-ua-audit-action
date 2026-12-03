# ADA Title II & PDF/UA-1 Auditor (GitHub Action)

[![Official MCP Registry — PDF/UA](https://img.shields.io/badge/MCP_Registry-wcag--pdf--ua--section--508-1d4ed8)](https://registry.modelcontextprotocol.io/v0.1/servers?search=pdf-ua)
[![Official MCP Registry — 28 CFR 35 Exceptions](https://img.shields.io/badge/MCP_Registry-28--cfr--35--undue--burden-1e3a8a)](https://registry.modelcontextprotocol.io/v0.1/servers?search=28-cfr-35-undue-burden-archived-pdf)
[![Official MCP Registry — EU EAA / EN 301 549](https://img.shields.io/badge/MCP_Registry-eaa--en--301--549-1e40af)](https://registry.modelcontextprotocol.io/v0.1/servers?search=en-301-549)
[![Chrome Web Store — SignalClip](https://img.shields.io/badge/Chrome_Web_Store-SignalClip_v1.0.1-d97706)](https://chromewebstore.google.com/detail/gmoeoooobgmecpnikopanmilbebjdphf)
[![Chrome Web Store — ContextGuard](https://img.shields.io/badge/Chrome_Web_Store-ContextGuard_v1.0.0-0f172a)](https://chromewebstore.google.com/detail/chdlakehgngdamohjclpefafedagegom)
[![Verified on TrustMRR](https://img.shields.io/badge/TrustMRR-Stripe_Verified-059669)](https://trustmrr.com/startup/second-foreman-llc)

Zero-dependency Python 3 GitHub Action that scans `**/*.pdf` in your repository for **ISO 14289-1 (PDF/UA-1)**, **EN 301 549 Clause 10**, and **WCAG 2.1 / 2.2 AA** accessibility conformance, writes a crisp Markdown audit table to `$GITHUB_STEP_SUMMARY`, emits pull-request file annotations, and optionally fails CI on non-compliant PDFs.

- **Zero external dependencies**: pure Python 3 standard library only (no `pip install`, no Docker build wait, executes in under 1 second).
- **Handles modern PDFs**: parses uncompressed objects as well as PDF 1.5+ `/ObjStm` compressed object streams and `/FlateDecode` XMP/content streams.
- **Built for ADA Title II, EU EAA (`EN 301 549`) & Section 508 teams**: municipalities, transit agencies, housing authorities, universities, EU/UK digital services, SaaS docs portals, and federal contractors.

> **Run Instantly in Your Browser (Zero File Upload) or Remediate a Failing PDF in 24 Hours:**
> - **[Zero-Upload PDF/UA-1 File Inspector](https://secondforeman.com/bidradar/pdf-ua-file-inspector/)** · **[Fillable AcroForm & VPAT 2.5 Auditor](https://secondforeman.com/bidradar/vpat-acroform-auditor/)** · **[Texas DIR PDAA, VADSIR & State Scorer](https://secondforeman.com/bidradar/state-procurement-pdaa-vadsir-scorer/)** · **[EU EAA / EN 301 549 Auditor](https://secondforeman.com/bidradar/eaa-en-301-549-auditor/)**
> - **Done-For-You 0-Failure `veraPDF 1.30.4` Remediation (Stripe / Gov P-Card / Net-30 PO):** [**$99 24-Hour Single-PDF Remediation (`<= 50` pages)**](https://secondforeman.com/api/checkout?plan=pdf99&from=github_action) · [**$2,500 Agency P-Card Block (`1,650` pages · `UEI: U4BYU2ELNVW1` / `CAGE: 280W0`) & Free Page-1 Proof**](https://secondforeman.com/ada-remediation/#pricing)
> - **Instant Self-Serve Pro Pass (Stripe):** [**$19 30-Day One-Time Pro Pass (`No Auto-Renewal`)**](https://secondforeman.com/api/checkout?plan=pass30&from=github_action) · [**Monthly Pro (`$29/mo`)**](https://secondforeman.com/api/checkout?plan=monthly&from=github_action) · [**Founding Annual Suite (`$149/yr`)**](https://secondforeman.com/api/checkout?plan=annual&from=github_action) — *billed via **Second Foreman Pro**; one instant `SC1.` key unlocks 500-PDF batch CSVs, automated VPAT 2.5 / PDAA / Annex V `.md`+`.csv` exports, `608Pass`, `BidRadar`, `ContextGuard` & `SignalClip`.*

---

## Quick Start

Add this workflow to `.github/workflows/pdf-accessibility.yml`:

```yaml
name: ADA Title II & PDF/UA-1 Audit

on:
  push:
    paths:
      - "**/*.pdf"
  pull_request:
    paths:
      - "**/*.pdf"

jobs:
  pdf-ua-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Audit repository PDFs for PDF/UA-1 & WCAG 2.1 AA
        uses: oneandroid-max/pdf-ua-audit-action@v1
        with:
          path: "."
          glob: "**/*.pdf"
          fail-on-error: "true"
          min-score: "90"
          fail-severity: "CRITICAL"
          write-summary: "true"
```

---

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `path` | `.` | Root directory or single PDF path to scan. |
| `glob` | `**/*.pdf` | Recursive glob pattern under `path`. |
| `fail-on-error` | `false` | Set to `true` to fail the CI job if any PDF violates `min-score` or `fail-severity`. |
| `min-score` | `90` | Minimum passing `passScore` (0–100) when `fail-on-error` is `true`. |
| `fail-severity` | `CRITICAL` | Minimum severity (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`) that triggers CI failure. |
| `write-summary` | `true` | Append Markdown audit table to `$GITHUB_STEP_SUMMARY`. |
| `output-json` | `""` | Optional file path to save the full JSON audit payload. |

## Outputs

| Output | Description |
| --- | --- |
| `total-pdfs` | Total number of PDFs scanned. |
| `passed-pdfs` | Count of PDFs scoring `PASS`. |
| `failed-pdfs` | Count of PDFs with conformance issues. |
| `average-score` | Average ISO 14289-1 / WCAG 2.1 AA score (0–100). |
| `estimated-remediation-usd` | Total estimated remediation cost in USD using Second Foreman LLC unit rates. |
| `report-json` | Path to the JSON report if `output-json` was provided. |

---

## Checks Performed

Every discovered PDF is audited for:

1. **`structTreeRoot`** — Tagged logical structure tree (`/StructTreeRoot`, ISO 14289-1 §7.1 / WCAG 1.3.1)
2. **`marked`** — `/MarkInfo << /Marked true >>` indicator (ISO 14289-1 §7.1)
3. **`lang`** — Primary BCP-47 document language (`/Lang`, WCAG 3.1.1 / ISO 14289-1 §7.2)
4. **`title`** — Meaningful document title (`dc:title` / Info `/Title`, WCAG 2.4.2; flags raw Word/filename prefixes)
5. **`displayDocTitle`** — `/ViewerPreferences << /DisplayDocTitle true >>` (ISO 14289-1 §7.1)
6. **`pdfUaXmp`** — XMP `pdfuaid:part=1` conformance identifier (ISO 14289-1 §5)
7. **`scannedImagePages`** — Image-only pages lacking OCR text (WCAG 1.4.5)
8. **`missingAltFigures`** — `/Figure` nodes missing `/Alt`/`/ActualText` or untagged raster images (WCAG 1.1.1)
9. **`tableCount` / `tableHeaderCount`** — `/Table` structures missing `/TH` header cells (WCAG 1.3.1)
10. **`formFieldCount` / `missingTooltips`** — Interactive AcroForm/Widget fields missing `/TU` tooltips (WCAG 4.1.2)

---

## Sample Job Summary Output

```markdown
## ADA Title II & PDF/UA-1 Accessibility Audit

- **PDFs Scanned:** 2 | **Passed:** 1 | **Failed:** 1 | **Avg Score:** 52.5/100 | **Est. Remediation:** $9.00

| File | Score | Severity | Pages | Tagged | Marked | Lang | Display Title | PDF/UA XMP | Scanned | Missing Alt | Forms (No /TU) | Est. Fix |
| --- | ---: | :---: | ---: | :---: | :---: | :---: | :---: | :---: | ---: | ---: | :---: | ---: |
| `docs/ada-guide.pdf` | 5/100 | **CRITICAL** | 6 | No | No | — | No | No | 0 | 13 | 0 | $9.00 |
| `docs/notice-remediated.pdf` | 100/100 | **PASS** | 1 | Yes | Yes | en-US | Yes | Yes | 0 | 0 | 0 | $0.00 |
```

---

## Local Usage & Unit Tests

```bash
# Audit all PDFs in the current directory
python3 audit_pdfs.py --path . --glob "**/*.pdf"

# Run the unit test suite
python3 -m unittest test_audit.py -v
```

---

## Need Failing PDFs Remediated or Live Web Pages Audited?

Every failing PDF in your CI summary links directly to **[Second Foreman LLC PDF/UA-1 Remediation](https://secondforeman.com/pdf-remediation/)**, alongside our Official Google Chrome Web Store **[SignalClip Extension (`v1.0.1`)](https://chromewebstore.google.com/detail/gmoeoooobgmecpnikopanmilbebjdphf)** and **[Browser Workbench](https://secondforeman.com/signalclip/)**:

- **$99 24-Hour Single-PDF Remediation (`<= 50` pages)**: [Order Turnkey 24h `PDF/UA-1` Remediation (`$99` One-Time Stripe / P-Card)](https://secondforeman.com/api/checkout?plan=pdf99&from=github_action) with a `0`-failed-rules **veraPDF 1.30.4** validation certificate.
- **Free Page-1 Proof (`/pdf-remediation/`)**: Send any failing PDF or URL (`> 50`-page bulk projects) and receive Page 1 tagged to ISO 14289-1 with a 0-failed-rules **veraPDF 1.30.4** report in 24 hours at zero cost.
- **Fixed-Fee Unit Schedule & `$2,500` Agency P-Card Block**: `$1.50/pg` standard text, `$3.00/pg` scanned OCR rebuild, `$4.50/pg` complex tables, `$25–$60` fillable AcroForms, or [`$2,500` prepaid 1,650-page Agency P-Card / PO block](https://secondforeman.com/ada-remediation/#pricing) (`SAM.gov` Active `UEI: U4BYU2ELNVW1` / `CAGE: 280W0`, Veteran-Owned Small Business).
- **State IT Procurement Accessibility, Texas DIR `1 TAC Ch. 206 & 213` PDAA/VADSIR, Washington `WaTech USER-01` (`WCAG 2.2 AA`) & Virginia `HB2541` Vendor Scorer (`/bidradar/state-procurement-pdaa-vadsir-scorer/`)**: Score 6-criterion PDAA organizational maturity, check `6`-section VADSIR solicitation response completeness & Texas `>$500,000` independent testing triggers, and verify multi-state `WCAG 2.1 / 2.2 AA` & `ISO 14289-1` procurement gates (`.md`/`.csv` Pro export · [TX DIR PDAA Guide](https://secondforeman.com/bidradar/guides/texas-dir-pdaa-vadsir-1-tac-213-guide/) · [WA USER-01 Guide](https://secondforeman.com/bidradar/guides/washington-watech-user-01-wcag-2-2-guide/) · [VA HB2541 Guide](https://secondforeman.com/bidradar/guides/virginia-hb2541-it-access-act-vendor-guide/)): [https://secondforeman.com/bidradar/state-procurement-pdaa-vadsir-scorer/](https://secondforeman.com/bidradar/state-procurement-pdaa-vadsir-scorer/)
- **DOJ ADA Title II Subpart H (`28 CFR §§ 35.104, 35.201(a)–(e), 35.204 & 35.205`) Archived PDF Exceptions & Undue-Burden Operational Triage Worksheet (`/bidradar/ada-title-ii-exceptions-undue-burden-worksheet/`)**: Evaluate all 4 cumulative archived-web-content prongs, preexisting conventional electronic documents, § 35.204 Head-of-Entity written-statement prerequisites, and § 35.205 minimal-impact factors while preserving mandatory `§ 35.160` on-request accessible fulfillment (`.md`/`.csv` Pro export · [28 CFR 35.201/35.204 Technical Guide](https://secondforeman.com/bidradar/guides/28-cfr-35-201-exceptions-35-204-undue-burden-guide/)): [https://secondforeman.com/bidradar/ada-title-ii-exceptions-undue-burden-worksheet/](https://secondforeman.com/bidradar/ada-title-ii-exceptions-undue-burden-worksheet/)
- **Zero-Upload European Accessibility Act (EAA) & `EN 301 549` (`v3.2.1` & `v4.1.1`) Web + PDF Readiness Auditor (`/bidradar/eaa-en-301-549-auditor/`)**: Audit local `.pdf` files 100% in browser RAM or remote `https://` websites/PDFs against **EN 301 549 Clause 9 (Web `WCAG 2.2 AA`) & Clause 10 (Non-Web Documents)** and export a `16`-clause **`Directive (EU) 2019/882` Annex V Automated Technical Self-Assessment Draft** (`.md`/`.csv` on Pro; [Clause 10 Technical Guide](https://secondforeman.com/bidradar/guides/en-301-549-v4-1-1-pdf-clause-10-audit/)): [https://secondforeman.com/bidradar/eaa-en-301-549-auditor/](https://secondforeman.com/bidradar/eaa-en-301-549-auditor/)
- **Zero-Upload Fillable PDF AcroForm, XFA Lockout & VPAT 2.5 Readiness Auditor (`/bidradar/vpat-acroform-auditor/`)**: Count interactive `/AcroForm` fields, verify `/TU` accessible tooltips & `/Tabs /S` order, catch banned `/XFA` streams, and generate a 14-criterion **ITI VPAT 2.5 Automated Technical Self-Assessment Draft** (`.md`/`.csv` on Pro) for Section 508, HHS Section 504 (`91 FR 25496`), DOJ Title II, and Colorado `HB21-1110`: [https://secondforeman.com/bidradar/vpat-acroform-auditor/](https://secondforeman.com/bidradar/vpat-acroform-auditor/)
- **Zero-Upload Browser & Remote ISO 14289-1 (`PDF/UA-1`) File Inspector (`/bidradar/pdf-ua-file-inspector/`)**: Inspect local `.pdf` files 100% in browser RAM (zero upload) or remote `https://` PDFs across 7 `PDF/UA-1` & WCAG 2.1 AA checkpoints, with `500`-PDF batch CSV export on Pro: [https://secondforeman.com/bidradar/pdf-ua-file-inspector/](https://secondforeman.com/bidradar/pdf-ua-file-inspector/)
- **SignalClip Chrome Extension & Browser Workbench ([1-Click Install on Chrome Web Store](https://chromewebstore.google.com/detail/gmoeoooobgmecpnikopanmilbebjdphf) · [`secondforeman.com/signalclip/`](https://secondforeman.com/signalclip/))**: Extract clean HTML tables, public contact rows, bulk repository/portal PDF links, and instant WCAG 2.2 AA quick-signals 100% locally in your browser (zero page content uploaded). `$0` Free tier (up to 25 rows + quick-signal check) or instant Stripe Pro unlock with USD/EUR/GBP/CAD Adaptive Pricing ([`$19` 30-Day One-Time Pro Pass (`No Auto-Renewal`)](https://secondforeman.com/api/checkout?plan=pass30&from=github_action) | [`$29/mo Pro Monthly`](https://secondforeman.com/api/checkout?plan=monthly&from=github_action) | [`$149/yr Founding Pass`](https://secondforeman.com/api/checkout?plan=annual&from=github_action)) for unlimited CSV/TSV/JSON export and one-click batch PDF downloads, plus [`$99` 24-Hour Single-PDF Remediation (`<= 50` pages)](https://secondforeman.com/api/checkout?plan=pdf99&from=github_action).
- **Live ADA Title II Website & Linked-PDF Exposure Scanner (Instant HTTPS Check)**: [https://secondforeman.com/bidradar/ada-website-pdf-scanner/](https://secondforeman.com/bidradar/ada-website-pdf-scanner/)
- **Free DOJ ADA Title II (`28 CFR Part 35`) PDF/UA-1 Cost & P-Card Estimator**: [https://secondforeman.com/bidradar/ada-title-ii-pdf-estimator/](https://secondforeman.com/bidradar/ada-title-ii-pdf-estimator/)
- **Official MCP Registry Servers (`v1.8.1` — `30` active servers incl. `io.github.oneandroid-max/texas-dir-pdaa-state-vpat`, `io.github.oneandroid-max/28-cfr-35-undue-burden-archived-pdf`, `io.github.oneandroid-max/eaa-en-301-549-accessibility`, `io.github.oneandroid-max/wcag-pdf-ua-section-508`, `io.github.oneandroid-max/ada-title-ii-pdf-inspector`, & `io.github.oneandroid-max/acroform-pdf-form-accessibility`)**: Connect any Streamable HTTP MCP client to `https://secondforeman.com/api/mcp` (`ada_score_state_procurement_pdaa`, `ada_triage_28cfr35_exceptions`, `ada_audit_eaa_en301549`, `ada_inspect_acroform_and_vpat`, `ada_inspect_public_pdf_ua` & `ada_audit_public_webpage` · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=texas-dir-pdaa-state-vpat) · [Glama Verified](https://glama.ai/mcp/servers/oneandroid-max/contextguard-mcp) · [TrustMRR Stripe-Verified](https://trustmrr.com/startup/second-foreman-llc)).
- **BidRadar Public-Bid & ADA Compliance Lead Alerts ([`secondforeman.com/bidradar/`](https://secondforeman.com/bidradar/))**: Live self-serve radar for web agencies and accessibility consultants tracking written/async municipal Website Redesign RFPs, ADA Title II `PDF/UA-1` remediation quotes, and sub-threshold P-Card opportunities.
- **ContextGuard CLI, MCP Server & Chrome Extension ([Chrome Web Store](https://chromewebstore.google.com/detail/chdlakehgngdamohjclpefafedagegom) · [`secondforeman.com/contextguard/`](https://secondforeman.com/contextguard/) · [`oneandroid-max/contextguard-mcp`](https://github.com/oneandroid-max/contextguard-mcp))**: Zero-dependency CLI (`npx --allow-git=all --yes github:oneandroid-max/contextguard-mcp audit .`), Chrome MV3 Side Panel, and Model Context Protocol server to slim oversized `CLAUDE.md` / `AGENTS.md` files and prevent AI-coding context-compaction loops.

## The Foreman's Guarantee & AI Disclosure

> *"You're on the job. I got the floor covered. Guaranteed. If not, you don't pay."*

If any remediated PDF delivered by Second Foreman LLC fails veraPDF 1.30.4 PDF/UA-1 validation, we remediate it at zero cost—or refund/waive the fee.

**Our AI assistant handles the automated scanning and tagging, and Paul Edward Lewis Jr., Founder & Managing Member of Second Foreman LLC, oversees and guarantees every deliverable.**

