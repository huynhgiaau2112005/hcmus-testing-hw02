# AI Audit Report

> **HW02 — Domain Testing on EShop** (Mandatory Appendix)

---

### Interaction 1

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 3, 2026, 8:35 PM (UTC+7) |
| **Your prompt** | Based on HW02 Requirements, please create empty templates (structure only, no content yet) for: `main-report.md`, `ai-audit-report.md`, `ai-critique.md`, and `git-commit-log.txt`. |
| **The AI output** | Created placeholder templates for all four submission files: report sections (intro, feature selection, per-feature domain/BVA headings), AI audit interaction blocks, AI critique section, and an empty git commit log file. |

---

### Interaction 2

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 3, 2026, 8:52 PM (UTC+7) |
| **Your prompt** | I selected FR-02 (Pool A — Login and account lockout). Please write the Domain Testing and Boundary Value Analysis sections for this feature in `main-report.md`, using the SRS in `eshop-sut/README.md` as reference. |
| **The AI output** | Drafted §3 FR-02: feature overview, step-by-step domain testing procedure, equivalence-class table (email/password/lockout partitions), BVA on `login_attempts` and lockout duration, and placeholder Exec. columns. |

---

### Interaction 3

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 3, 2026, 9:18 PM (UTC+7) |
| **Your prompt** | The Pool A test cases are wrong — expected results must reflect **intended** behaviour from the SRS, not what the code currently implements. Please fix the FR-02 section in `main-report.md`. |
| **The AI output** | Rewrote FR-02 expected results from SRS only: +1 per failed login, lock after 3rd failure, 30-second lockout, lockout message in UI, `type="email"` validation. Removed implementation-based oracles from test case tables. |

---

### Interaction 4

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 3, 2026, 9:40 PM (UTC+7) |
| **Your prompt** | I selected FR-08 (Pool B — Checkout). Please write the Domain Testing and Boundary Value Analysis sections for checkout in `main-report.md`, following the SRS. |
| **The AI output** | Drafted §4 FR-08: intended rules (logged-in only, server-calculated total, cart cleared), domain test cases for auth and cart total, BVA for empty cart and non-editable total field. |

---

### Interaction 5

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 4, 2026, 8:10 AM (UTC+7) |
| **Your prompt** | In the FR-08 section, please use only FR-08 rules — remove coupon test cases and any references to FR-09. Checkout scope is confirm order from cart, not coupon logic. |
| **The AI output** | Removed coupon-related rules and test cases from §4. Kept checkout-only domain/BVA cases (authentication, product list display, non-editable total, server recalculation, empty cart). Updated TC counts for FR-08. |

---

### Interaction 6

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 4, 2026, 8:25 AM (UTC+7) |
| **Your prompt** | I selected FR-19 (Pool C — Admin user management). Please write the Domain Testing and Boundary Value Analysis sections for this feature in `main-report.md`. |
| **The AI output** | Drafted §5 FR-19: intended rules (list users without passwords, delete except own account), domain cases for list/delete/admin login, BVA for self-delete vs. other-user delete and role display in the table. |

---

### Interaction 7

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 4, 2026, 8:42 AM (UTC+7) |
| **Your prompt** | DT-19-05 (delete non-existent user ID) cannot be tested — the admin UI only shows existing accounts with a **Xóa** button. Please remove unsuitable test cases from the FR-19 section. |
| **The AI output** | Removed UI-unreachable delete cases (non-existent/invalid IDs). Renumbered remaining FR-19 domain and BVA cases. Kept only UI-reachable partitions: delete another user, delete own admin row, list display. |

---

### Interaction 8

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 4, 2026, 9:10 AM (UTC+7) |
| **Your prompt** | I selected FR-05 (Pool D — Mobile product listing and search). Please write the Domain Testing and Boundary Value Analysis sections for this feature in `main-report.md`. |
| **The AI output** | Drafted §6 FR-05: intended rules (grid, search by name, safe keyword display, loading, empty state), domain cases for search partitions and listing, BVA for search string length and result count. |

---

### Interaction 9

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 4, 2026, 9:28 AM (UTC+7) |
| **Your prompt** | Product detail, quantity, and cart are not in FR-05 scope. Read README.md FR-05 carefully and remove all out-of-scope test cases from the Pool D section. |
| **The AI output** | Removed product detail, quantity, and cart cases from §6. Kept FR-05-only cases: search (empty, match, no match, special characters), listing grid, price on list, loading indicator, empty state. Updated TC counts. |

---

### Interaction 10

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 4, 2026, 9:36 AM (UTC+7) |
| **Your prompt** | In the Intended rules header for each pool section, please cite only that pool's FR (FR-02, FR-08, FR-19, FR-05) — do not mix in other FR numbers. |
| **The AI output** | Updated intended-rules headers and overview text in all four sections to reference a single FR each. Removed cross-references to FR-09, FR-12, FR-22, and SEC requirements from section headers. |

---

### Interaction 11

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 4, 2026, 4:05 PM (UTC+7) |
| **Your prompt** | I finished executing tests across all four pools. Based on the Fail results in the Exec. column, please write §7 Bug Summary in `main-report.md` — group related failures, include severity, intended vs actual. |
| **The AI output** | Filled §7 Bug Summary from 13 failed TCs → 7 unique bugs (BUG-02-01…04, BUG-08-01, BUG-19-01, BUG-05-01) with severity, intended (SRS), actual (observed), and related TC IDs per pool. |

---

### Interaction 12

| Field | Content |
|-------|---------|
| **Name of the AI tool** | Cursor Agent (Claude) |
| **Date and time** | July 5, 2026, 3:42 PM (UTC+7) |
| **Your prompt** | Please update §7 Bug Summary with a Pool column (A–D) and refine the Actual (observed) descriptions. Also complete §8 Test Execution Summary with executed/passed/failed counts per feature. |
| **The AI output** | Added Pool column to bug table, per-pool summary line (4+1+1+1 bugs), and filled §8 execution summary: 48 executed, 35 passed, 13 failed across FR-02 (18 TCs), FR-08 (9), FR-19 (9), FR-05 (12). |
