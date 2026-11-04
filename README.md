# Reproducible Retention Analysis: MCP + Agent Pipeline

An open, deterministic cohort retention and inferred churn pipeline built on real public transaction data, exposed via a read-only **Model Context Protocol (MCP)** server and automated **reproducible retention reporting agent** (which operates as a static benchmark report on the historical UCI dataset and only functions as a recurring weekly monitor when connected to a live Shopify store).

## 1. Problem Statement & Core Claim
Retention analyses frequently fail basic reproducibility checks because churn definitions are implicit, data cleaning happens ad-hoc in spreadsheets, or relative dates (`NOW()`) cause historical numbers to drift.

**Core Claim:** Anyone can clone this repository, run `make reproduce`, and obtain the exact same cohort retention tables, exclusions ledger, and inferred churn sensitivity numbers—verified down to the SHA-256 hash of every output artifact.

## 2. Goals & Non-Goals
- **Goals:**
  1. Compute cohort retention, inferred churn, and personalized at-risk flags using pre-registered definitions (`docs/METRICS.md`).
  2. Surface real data-quality defects via an auditable **Exclusions Ledger** where `Raw Rows - Exclusions = Analysis Rows`.
  3. Enforce cryptographic provenance via a `run_manifest.json` stamping raw data hashes, git commit, and package versions.
  4. Expose read-only MCP tools so Claude can query verifiable numbers without hallucinating calculations.
  5. Demonstrate live/fixture Shopify Selling Plan & Subscription Contract health checks in isolation.
- **Non-Goals:**
  - Predicting churn with black-box ML models.
  - Claiming non-contractual gift-ware findings generalize to SaaS or recurring subscription businesses.
  - Merging or reconciling the Shopify test store with the UCI transaction warehouse.

## 3. Dataset Attribution & License
- **Dataset:** [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (`1,067,371` raw rows across two workbook sheets covering `2009-12-01` to `2011-12-09`).
- **Credit:** Daqing Chen, Course Director: MSc Data Science, School of Engineering, London South Bank University, UK.
- **License:** Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Raw files are fetched directly from UCI via `make data` and verified by SHA-256 checksum.

## 4. Data Quality Findings & Exclusions Ledger
Rather than silently dropping malformed rows, `analysis/health.py` classifies every row sequentially across five mutually exclusive rules:

| Priority | Rule ID | Marginal Failing Rows (`rules[]`) | Sequential Ledger Exclusions (`exclusions_by_rule`) | Prior-Rule Overlap |
|---|---|---|---|---|
| 1 | `1_EXACT_DUPLICATE` | `34,335` | `34,335` | `0` |
| 2 | `2_MISSING_CUSTOMER_ID` | `243,007` | `235,151` | `7,856` |
| 3 | `3_CANCELLATION_INVOICE` | `19,494` | `18,390` | `1,104` |
| 4 | `4_NON_PRODUCT_STOCK_CODE` | `5,680` | `2,858` | `2,822` |
| 5 | `5_INVALID_QTY_OR_PRICE` | `6,207` | `60` | `6,147` |
| **Total** | — | **`308,723` (un-deduplicated)** | **`290,794` (mutually exclusive)** | **`17,929`** |

> **Why Ledger Counts Differ from Marginal Rule Counts:** `reconciliation.exclusions_by_rule` evaluates rules 1–5 sequentially in a single `CASE WHEN` waterfall so every excluded row is counted exactly once (`1,067,371 - 290,794 = 776,577` clean rows). In `health_report.json`, `rules[].raw_failing_count` reports the independent marginal count of raw rows matching each defect condition prior to earlier waterfall exclusions (with note: Rule 3, 4, and 5 marginal queries in `health.py` do not filter `customer_id IS NOT NULL`, so rows failing multiple rules appear in each rule's marginal count).

## 5. Pre-Registered Metric Definitions & Sensitivity Context
Full equations live in [docs/METRICS.md](https://www.google.com/search?q=docs/METRICS.md):
- **Anchor Timestamp (`T_MAX`):** `2011-12-09` (`MAX(invoice_date)`), preventing clock drift.
- **Non-Monotonic Cohort Retention:** Share of a cohort active in month $C_0 + n$. Because customers can skip a month and return later, retention curves are non-monotonic.
- **Inferred Churn & Right-Censoring:** Evaluated across $T \in \lbrace 60, 90, 120, 180 \rbrace$ days plus the empirical 75th percentile of inter-purchase gaps. Customers acquired within $T$ days of `T_MAX` are flagged as **right-censored** and excluded from the denominator.
- **At-Risk Customers:** Repeat customers ($\ge 3$ active purchase days) whose days since last purchase exceeds $\max(1.5 \times \text{median-gap}, \text{median-gap} + 14)$.

## 6. Shopify Subscription Layer Learnings
- Built against the post-January 2026 **Shopify Dev Dashboard** OAuth Client Credentials flow (`shopify/client.py`).
- Demonstrates how contractual subscriptions (`ACTIVE`, `PAUSED`, `CANCELLED` via `SubscriptionContract` and `SellingPlan`) differ structurally from inferred retail churn.
- Includes automated integrity checks for orphan selling-plan orders missing a contract ID and active contracts missing a `nextBillingDate`.

## 7. Deterministic Claim Checker & Known Limits
Before any generated retention report is published (`src/agent/weekly_report.py`), `grade_report()` in `src/agent/claim_checker.py` extracts claims into `reports/claims.json`, verifies sentence-level coverage against `src/agent/coverage_allowlist.json`, runs deterministic arithmetic and method-validity verifiers (`value`, `difference`, `ci_overlap`, and `METHOD_RULES`), and allows at most one revision pass before gating the report.

**Known Limits:**
- **Verifies against tool output, not reality:** It checks that the report matches the JSON returned by the MCP tools, so a bug inside an upstream data tool is outside its scope (and is covered instead by `tests/test_invariants.py`).
- **Checks only registered claim types:** Only `value`, `difference`, and `ci_overlap` claims are verified deterministically; all other claims are classified as `other` and reported as `UNVERIFIABLE` instead of silently passing.
- **Extractor recall is measured, not assumed:** Because the extractor is an LLM, sentence-level recall is deterministically measured and gated by `check_coverage()` rather than assumed to be complete.
- **Method rules catch known bad patterns, not every flaw in reasoning:** `METHOD_RULES` catches specific statistical anti-patterns (interpreting CI non-overlap across nested customer thresholds as a significance test, unhedged causal wording on observational data, and claiming significance without a test statistic in tool outputs), not arbitrary reasoning errors.

## 8. Quickstart (One-Command Reproduction)
```bash
git clone <repo-url>
cd reproducible-retention-mcp
pip install -e .
make reproduce
make report
```
