# ADA Title II & PDF/UA-1 Auditor (GitHub Action)

Zero-dependency Python 3 GitHub Action that scans `**/*.pdf` in your repository for **ISO 14289-1 (PDF/UA-1)** and **WCAG 2.1 AA** accessibility conformance, writes a crisp Markdown audit table to `$GITHUB_STEP_SUMMARY`, emits pull-request file annotations, and optionally fails CI on non-compliant PDFs.

- **Zero external dependencies**: pure Python 3 standard library only (no `pip install`, no Docker build wait, executes in under 1 second).
- **Handles modern PDFs**: parses uncompressed objects as well as PDF 1.5+ `/ObjStm` compressed object streams and `/FlateDecode` XMP/content streams.
- **Built for ADA Title II & Section 508 teams**: municipalities, transit agencies, housing authorities, universities, SaaS docs portals, and federal contractors.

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

Every failing PDF in your CI summary links directly to **[Second Foreman LLC PDF/UA-1 Remediation](https://secondforeman.com/pdf-remediation/)**, alongside our browser-local **[SignalClip Web & Chrome MV3 Workbench](https://secondforeman.com/signalclip/)**:

- **Free Page-1 Proof (`/pdf-remediation/`)**: Send any failing PDF or URL and receive Page 1 tagged to ISO 14289-1 with a 0-failed-rules **veraPDF 1.30.4** report in 24 hours at zero cost.
- **Fixed-Fee Unit Schedule**: `$1.50/pg` standard text, `$3.00/pg` scanned OCR rebuild, `$4.50/pg` complex tables, `$25–$60` fillable AcroForms, or `$2,500` prepaid 1,650-page Government P-Card / PO block (SAM.gov UEI `U4BYU2ELNVW1`, Veteran-Owned Small Business).
- **SignalClip Browser-Local Workbench (`/signalclip/`)**: Extract clean HTML tables, public contact rows, bulk repository/portal PDF links, and instant WCAG 2.2 AA quick-signals 100% locally in your browser (zero page content uploaded). `$0` Free tier (up to 25 rows + quick-signal check) or instant Stripe Pro unlock ([`$29/mo Pro Monthly`](https://buy.stripe.com/bJeaEWbzU1Cd3Lt3wsfUQ05) | [`$149/yr Founding Pass`](https://buy.stripe.com/8x214meM6cgRchZ1okfUQ06)) for unlimited CSV/TSV/JSON export and one-click batch PDF downloads.
- **Zero-Upload Fillable PDF AcroForm, XFA Lockout & VPAT 2.5 Readiness Auditor (`/bidradar/vpat-acroform-auditor/`)**: Count interactive `/AcroForm` fields, verify `/TU` accessible tooltips & `/Tabs /S` order, catch banned `/XFA` streams, and generate a 14-criterion **ITI VPAT 2.5 Automated Technical Self-Assessment Draft** (`.md`/`.csv` on Pro) for Section 508, HHS Section 504 (`91 FR 25496`), DOJ Title II, and Colorado `HB21-1110`: [https://secondforeman.com/bidradar/vpat-acroform-auditor/](https://secondforeman.com/bidradar/vpat-acroform-auditor/)
- **Zero-Upload Browser & Remote ISO 14289-1 (`PDF/UA-1`) File Inspector (`/bidradar/pdf-ua-file-inspector/`)**: Inspect local `.pdf` files 100% in browser RAM (zero upload) or remote `https://` PDFs across 7 `PDF/UA-1` & WCAG 2.1 AA checkpoints, with `500`-PDF batch CSV export on Pro: [https://secondforeman.com/bidradar/pdf-ua-file-inspector/](https://secondforeman.com/bidradar/pdf-ua-file-inspector/)
- **Live ADA Title II Website & Linked-PDF Exposure Scanner (Instant HTTPS Check)**: [https://secondforeman.com/bidradar/ada-website-pdf-scanner/](https://secondforeman.com/bidradar/ada-website-pdf-scanner/)
- **Free DOJ ADA Title II (`28 CFR Part 35`) PDF/UA-1 Cost & P-Card Estimator**: [https://secondforeman.com/bidradar/ada-title-ii-pdf-estimator/](https://secondforeman.com/bidradar/ada-title-ii-pdf-estimator/)
- **Official MCP Registry Servers (`io.github.oneandroid-max/wcag-pdf-ua-section-508`, `io.github.oneandroid-max/ada-title-ii-pdf-inspector`, & `io.github.oneandroid-max/acroform-pdf-form-accessibility`)**: Connect any Streamable HTTP MCP client to `https://secondforeman.com/api/mcp` (`ada_inspect_acroform_and_vpat`, `ada_inspect_public_pdf_ua` & `ada_audit_public_webpage` · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=pdf-ua) · [Glama Verified](https://glama.ai/mcp/servers/oneandroid-max/contextguard-mcp) · [TrustMRR Stripe-Verified](https://trustmrr.com/startup/second-foreman-llc)).
- **BidRadar Public-Bid & ADA Compliance Lead Alerts ([`secondforeman.com/bidradar/`](https://secondforeman.com/bidradar/))**: Live self-serve radar for web agencies and accessibility consultants tracking written/async municipal Website Redesign RFPs, ADA Title II `PDF/UA-1` remediation quotes, and sub-threshold P-Card opportunities.
- **ContextGuard CLI & MCP Server ([`secondforeman.com/contextguard/`](https://secondforeman.com/contextguard/) · [`oneandroid-max/contextguard-mcp`](https://github.com/oneandroid-max/contextguard-mcp))**: Zero-dependency CLI (`npx --allow-git=all --yes github:oneandroid-max/contextguard-mcp audit .`) and Model Context Protocol server to slim oversized `CLAUDE.md` / `AGENTS.md` files and prevent AI-coding context-compaction loops.

## The Foreman's Guarantee & AI Disclosure

> *"You're on the job. I got the floor covered. Guaranteed. If not, you don't pay."*

If any remediated PDF delivered by Second Foreman LLC fails veraPDF 1.30.4 PDF/UA-1 validation, we remediate it at zero cost—or refund/waive the fee.

**Our AI assistant handles the automated scanning and tagging, and Paul Edward Lewis Jr., Founder & Managing Member of Second Foreman LLC, oversees and guarantees every deliverable.**

