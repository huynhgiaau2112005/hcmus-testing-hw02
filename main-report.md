# HW02 — Domain Testing on EShop

**Exercise ID:** HW02-AI  
**Student:** Huỳnh Gia Âu  
**Student ID:** 23127153  
**SUT:** [EShop](https://github.com/ttbhanh/eshop-sut)  
**Date:** July 3, 2026

---

## 1. Introduction

This report documents the application of **Domain Testing** and **Boundary Value Analysis (BVA)** to four selected features of the EShop system under test (SUT). AI tools (Cursor Agent) were used as a disciplined assistant to identify input domains, partition equivalence classes, and derive test cases. All AI-generated results were reviewed against the **System Requirements Specification** (`eshop-sut/README.md`) before inclusion in this report.

**Important:** Every test case in this report states the **intended** expected result according to the SRS. The purpose of executing these tests is to compare actual system behaviour against the specification and **discover defects** where the implementation deviates. A failing test (actual ≠ expected) indicates a bug in the SUT, not an error in the test design.

**Bloom-AI levels targeted:** G9.2 (Apply), G9.3 (Analyse).

---

## 2. Feature Selection


| Pool | Feature ID | Feature Name               | Platform                   |
| ---- | ---------- | -------------------------- | -------------------------- |
| A    | FR-02      | Login and account lockout  | Web (`frontend-web`)       |
| B    | FR-08      | Checkout                   | Web (`frontend-web`)       |
| C    | FR-19      | User management (admin)    | Admin (`frontend-admin`)   |
| D    | FR-05      | Product listing and search | Mobile (`frontend-mobile`) |


---

## 3. FR-02 — Login and Account Lockout (Pool A)

### 3.1 Feature Overview (Intended — per SRS)

Users log in with **Email** and **Password** via `POST /api/login`.

**Intended rules (FR-02):**


| Rule                 | Intended behaviour                                                                 |
| -------------------- | ---------------------------------------------------------------------------------- |
| Email field          | `type="email"` with HTML5 format validation                                        |
| Failed login counter | Increments by **exactly 1** per failed attempt                                     |
| Account lockout      | After **3 or more** consecutive failed attempts, account locked for **30 seconds** |
| Lockout feedback     | System returns an appropriate error message to the user                            |
| Successful login     | Returns JWT; counter reset to 0; token stored client-side                          |
| Security messaging   | Does not reveal whether email exists vs. wrong password                            |


---

### 3.2 Domain Testing

#### Step-by-step procedure

1. **Identify inputs:** `email`, `password`.
2. **Partition email:** empty, invalid format, non-existent account, existing unlocked account, existing locked account.
3. **Partition password:** empty, correct, incorrect.
4. **Combine** inputs where interactions matter (e.g., correct password while account is locked).
5. **Select one representative per equivalence class.**
6. **Define expected results from the SRS** — not from reading source code.

#### Equivalence classes and test cases


| TC ID    | Email partition                  | Password partition  | Account state                   | Expected result (intended)                                  | Exec. |
| -------- | -------------------------------- | ------------------- | ------------------------------- | ----------------------------------------------------------- | ----- |
| DT-02-01 | Empty                            | Any                 | —                               | Form rejects submit; email field flagged as required        | Pass  |
| DT-02-02 | Invalid format (`notanemail`)    | Any                 | —                               | HTML5 email validation blocks submit                        | Fail  |
| DT-02-03 | Non-existent (`nobody@test.com`) | Any                 | —                               | Login fails; generic error (no hint that email is unknown)  | Pass  |
| DT-02-04 | Existing, unlocked               | Correct             | `login_attempts = 0`            | 200 — JWT returned; `login_attempts` reset to 0             | Pass  |
| DT-02-05 | Existing, unlocked               | Incorrect           | `login_attempts = 0`            | 401 — login fails; `login_attempts` → 1                     | Pass  |
| DT-02-06 | Existing, unlocked               | Incorrect           | After 1st fail (`attempts = 1`) | 401 — login fails; `login_attempts` → 2                     | Pass  |
| DT-02-07 | Existing, unlocked               | Incorrect           | After 2nd fail (`attempts = 2`) | 401 — login fails; `login_attempts` → 3; account **locked** | Fail  |
| DT-02-08 | Existing, locked                 | Any (incl. correct) | `locked_until` in future        | Login rejected with lockout error message shown to user     | Fail  |
| DT-02-09 | Existing                         | Correct             | Lock expired (after 30 s)       | 200 — login succeeds; counter reset                         | Fail  |
| DT-02-10 | Existing, locked                 | Any                 | Web UI                          | Lockout error message displayed (not a generic message)     | Fail  |


---

### 3.3 Boundary Value Analysis

#### Step-by-step procedure

1. **Identify ordered domains:** `login_attempts` (0 → 1 → 2 → 3), `locked_until` relative to current time.
2. **Apply BVA** at lockout threshold: attempts at 2 (below lock), 3 (at lock), and after lock expiry.
3. **Apply BVA** on lockout duration: 29 s, 30 s, 31 s after lock triggered.
4. **Define expected results from intended lockout rules** (+1 per fail, lock at 3, duration 30 s).

#### Boundary test cases


| TC ID    | Variable         | Boundary value  | Input / state                  | Expected result (intended)       | Exec. |
| -------- | ---------------- | --------------- | ------------------------------ | -------------------------------- | ----- |
| BV-02-01 | `login_attempts` | 0               | 1st wrong password             | Attempts → 1; account not locked | Pass  |
| BV-02-02 | `login_attempts` | 2               | 3rd consecutive wrong password | Attempts → 3; account locked     | Fail  |
| BV-02-03 | `login_attempts` | 3               | Any login while locked         | Login rejected — lockout active  | Pass  |
| BV-02-04 | Lock duration    | 29 s after lock | Correct password               | Login still rejected             | Fail  |
| BV-02-05 | Lock duration    | 30 s after lock | Correct password               | Lock expired; login allowed      | Fail  |
| BV-02-06 | Lock duration    | 31 s after lock | Correct password               | Login succeeds                   | Fail  |
| BV-02-07 | Password         | Empty string    | Submit login form              | Form blocks submit (`required`)  | Pass  |
| BV-02-08 | Email            | Empty string    | Submit login form              | Form blocks submit (`required`)  | Pass  |


---

### 3.4 AI Gap Analysis


| Gap                           | Description                                                                                                        | Why AI missed it                                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Used implementation as oracle | AI initially wrote expected results based on source code (`login_attempts + 2`, 3-minute lock) instead of the SRS. | Prompt did not explicitly require deriving expectations from the specification only. |
| Lockout UI message            | AI focused on API status codes without checking that the web UI must surface the lockout message (FR-02).          | Frontend error-handling paths were not in scope of the initial prompt.               |


---

## 4. FR-08 — Checkout (Pool B)

### 4.1 Feature Overview (Intended — per SRS)

Checkout allows a logged-in user to confirm an order from the shopping cart.

**Intended rules (FR-08):**


| Rule              | Intended behaviour                                                        |
| ----------------- | ------------------------------------------------------------------------- |
| Authentication    | Only logged-in users may checkout                                         |
| Product list      | Checkout UI shows the full list of products being ordered                 |
| Total amount      | Calculated automatically from cart; **not editable** by the user          |
| Server validation | Backend recalculates total; **does not trust** client-sent `total_amount` |
| Post-checkout     | Cart is cleared after successful payment                                  |


---

### 4.2 Domain Testing

#### Step-by-step procedure

1. **Identify inputs:** authentication state, cart contents.
2. **Partition auth:** not logged in vs. logged in.
3. **Partition cart:** empty, non-empty with known total.
4. **Define expected results from FR-08 only** — total is server-calculated and not user-editable.

#### Equivalence classes and test cases


| TC ID    | Auth          | Cart total       | Expected result (intended)                                          | Exec. |
| -------- | ------------- | ---------------- | ------------------------------------------------------------------- | ----- |
| DT-08-01 | Logged in     | 400,000 ₫        | Order created with server-calculated total; cart cleared            | Pass  |
| DT-08-02 | Not logged in | Any              | Checkout blocked — 401 unauthorized                                 | Fail  |
| DT-08-03 | Logged in     | Non-empty cart   | Checkout shows full list of products in the order                   | Pass  |
| DT-08-04 | Logged in     | 50,000 ₫ (cart)  | Order total = 50,000 ₫ (server-calculated); user cannot edit it     | Pass  |
| DT-08-05 | Logged in     | Known cart total | Client-sent lower `total_amount` is ignored; server uses cart total | Pass  |


---

### 4.3 Boundary Value Analysis

#### Step-by-step procedure

1. **Boundaries on cart total:** empty cart (0), single-item minimum, multi-item sum.
2. **Total display:** displayed total must equal the sum of line items.

#### Boundary test cases


| TC ID    | Cart / total        | Boundary      | Expected result (intended)               | Exec. |
| -------- | ------------------- | ------------- | ---------------------------------------- | ----- |
| BV-08-01 | 0 ₫                 | Empty cart    | Checkout rejected or empty-cart message  | Pass  |
| BV-08-02 | One item (min cart) | Minimum order | Checkout succeeds with that item total   | Pass  |
| BV-08-03 | Multi-item cart     | Sum of lines  | Displayed total equals sum of line items | Pass  |
| BV-08-04 | Total field         | Not editable  | User cannot change payment total         | Pass  |


---

### 4.4 AI Gap Analysis


| Gap                           | Description                                                                                                                                                                                       | Why AI missed it                                                                                |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Used implementation as oracle | AI described editable `total_amount` as expected behaviour.                                                                                                                                       | AI read source code instead of FR-08.                                                           |
| Out-of-scope coupon cases     | AI included coupon rules and test cases (min order, percent/fixed discount, usage limits). Those belong to another feature, not FR-08. They were removed; this section keeps only checkout rules. | AI treated the whole checkout page (including coupons) as FR-08 instead of reading FR-08 alone. |


---

## 5. FR-19 — User Management, Admin (Pool C)

### 5.1 Feature Overview (Intended — per SRS)

Admin manages users through the admin panel.

**Intended rules (FR-19):**


| Rule        | Intended behaviour                                                         |
| ----------- | -------------------------------------------------------------------------- |
| List users  | Admin views all users; passwords are **never** exposed                     |
| Delete user | Admin may delete any user **except their own currently logged-in account** |


**Admin UI displays:** user list with ID, Email, Role, Phone; delete action per row.

---

### 5.2 Domain Testing

#### Step-by-step procedure

1. **Identify operations:** list users, delete user (admin login is prerequisite).
2. **Partition delete target (UI-reachable only):** existing other user in the list, own admin account (Xóa on the logged-in admin row).
3. **Exclude UI-unreachable partitions:** non-existent / arbitrary IDs — the admin UI only lists existing accounts and only offers **Xóa** on those rows, so there is no UI path to delete a non-existent ID.
4. **Define expected results from FR-19 only.**

#### Equivalence classes and test cases


| TC ID    | Operation   | Auth / role                          | Input                  | Expected result (intended)                   | Exec. |
| -------- | ----------- | ------------------------------------ | ---------------------- | -------------------------------------------- | ----- |
| DT-19-01 | List users  | Admin                                | —                      | User list returned; no passwords in response | Pass  |
| DT-19-02 | List users  | UI (admin)                           | —                      | Table shows users; no password column        | Pass  |
| DT-19-03 | Delete user | Admin                                | Existing other user ID | User deleted successfully                    | Pass  |
| DT-19-04 | Delete user | Admin                                | Own admin ID (UI row)  | Rejected — cannot delete own account         | Fail  |
| DT-19-05 | Admin login | `admin@eshop.com` / correct password | —                      | Access granted to Users tab                  | Pass  |


---

### 5.3 Boundary Value Analysis

#### Step-by-step procedure

1. **Scope boundaries to UI-reachable values:** delete targets are only IDs shown in the user table (existing accounts).
2. **Self vs. other:** own admin row vs. another user row (minimum / maximum meaningful delete targets in the list).
3. **Role values:** `admin` and `user` displayed correctly in the list.

#### Boundary test cases


| TC ID    | Variable       | Boundary value                      | Expected result (intended)            | Exec. |
| -------- | -------------- | ----------------------------------- | ------------------------------------- | ----- |
| BV-19-01 | `id`           | First other user in list (not self) | Delete succeeds                       | Pass  |
| BV-19-02 | Self-delete    | Logged-in admin's own ID (UI row)   | Operation rejected with error message | Fail  |
| BV-19-03 | `role` in list | `admin`                             | Displayed in table                    | Pass  |
| BV-19-04 | `role` in list | `user`                              | Displayed in table                    | Pass  |


---

### 5.4 AI Gap Analysis


| Gap                               | Description                                                                                                                                                  | Why AI missed it                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| Used implementation as oracle     | AI initially treated silent delete success as normal behaviour.                                                                                              | AI analysed code defects instead of FR-19.                                                  |
| Self-delete protection            | AI did not initially prioritise the "cannot delete own account" rule from FR-19.                                                                             | Prompt lacked explicit SRS reference for admin delete constraints.                          |
| Out-of-scope access-control cases | AI included cases for non-admin JWT / no token → 403 on admin APIs. This section keeps only FR-19: list users (no passwords) and delete (except self).       | AI mixed access control with user management.                                               |
| UI-unreachable delete partitions  | AI designed cases for non-existent / invalid IDs. The admin UI only lists existing accounts and only allows **Xóa** on those rows. Those cases were removed. | AI derived partitions from the API path parameter (`:id`) without checking UI reachability. |


---

## 6. FR-05 — Product Listing and Search (Pool D, Mobile)

### 6.1 Feature Overview (Intended — per SRS)

**Scope (FR-05 only):** home product list and search. Product detail and cart/quantity are **out of scope**.

**Intended rules (FR-05):**


| Rule         | Intended behaviour                                                               |
| ------------ | -------------------------------------------------------------------------------- |
| Product grid | Shows image (with alt text), name, price formatted as ₫ with thousand separators |
| Search       | Filters products by name                                                         |
| Safe keyword | Search keyword displayed safely (no HTML rendering)                              |
| Loading      | Loading indicator shown while fetching data                                      |
| Empty state  | Friendly message when search returns no results                                  |


---

### 6.2 Domain Testing

#### Step-by-step procedure

1. **Identify inputs:** search keyword only (FR-05 has no quantity or detail inputs).
2. **Partition search:** empty (show all), matching keyword, no match, special / unsafe characters.
3. **Partition listing:** initial load of the product grid.
4. **Partition feedback states:** loading, empty state.
5. **Define expected results from FR-05 only.**

#### Equivalence classes and test cases


| TC ID    | Input domain | Value / action                 | Expected result (intended)                                                  | Exec. |
| -------- | ------------ | ------------------------------ | --------------------------------------------------------------------------- | ----- |
| DT-05-01 | Search       | Empty → "Tìm"                  | All products listed                                                         | Pass  |
| DT-05-02 | Search       | `"iPhone"`                     | Only products whose name contains keyword                                   | Pass  |
| DT-05-03 | Search       | `"ZZZNOTFOUND"`                | Empty list with friendly empty-state message                                | Pass  |
| DT-05-04 | Search       | `' OR '1'='1` / HTML-like text | Treated as literal search text; keyword shown safely (not rendered as HTML) | Fail  |
| DT-05-05 | Listing      | App launch                     | Grid shows products with image, name, price (₫, thousand separators)        | Pass  |
| DT-05-06 | Listing      | Any product card               | Price on the list displayed as a number with ₫ and thousand separators      | Pass  |
| DT-05-07 | Loading      | App launch / search            | Loading indicator shown during fetch                                        | Pass  |


---

### 6.3 Boundary Value Analysis

#### Step-by-step procedure

1. **Search string length:** empty, 1 character, very long string (handled safely).
2. **Result count:** 0 matches (empty state) vs. full catalog.
3. **Price display on list cards:** formatted currency on the grid (not detail screen).

#### Boundary test cases


| TC ID    | Variable      | Boundary value      | Expected result (intended)                   | Exec. |
| -------- | ------------- | ------------------- | -------------------------------------------- | ----- |
| BV-05-01 | `search`      | `""`                | Full product list returned                   | Pass  |
| BV-05-02 | `search`      | `"a"` (1 char)      | Partial name matches only                    | Pass  |
| BV-05-03 | `search`      | 1000+ char string   | Handled safely; no server crash or injection | Pass  |
| BV-05-04 | Results       | 0 matches           | Empty-state message displayed                | Pass  |
| BV-05-05 | Price display | Any product on list | Price shown as number with ₫ formatting      | Pass  |


---

### 6.4 AI Gap Analysis


| Gap                           | Description                                                                                                                                                                                                | Why AI missed it                                                                        |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Used implementation as oracle | AI expected implementation defects as normal outcomes.                                                                                                                                                     | AI documented code bugs as expected behaviour instead of FR-05.                         |
| Out-of-scope cases            | AI included product detail (**Xem chi tiết**), quantity, and cart cases under FR-05. FR-05 covers only list + search (grid, search, loading, empty state, safe keyword display). Those cases were removed. | AI treated the whole mobile product flow as one feature instead of reading FR-05 alone. |
| Product ID partitions         | AI also designed cases around product `id`. IDs are not part of FR-05 UI and are not shown on the list.                                                                                                    | AI modelled `GET /api/products/:id` rather than FR-05 list/search only.                 |


---

## 7. Bug Summary

Bugs are recorded when **actual behaviour ≠ intended behaviour** during test execution (Exec. = **Fail**). Related TCs that share the same root cause are grouped into one bug. Screenshots are stored in the **Bug reports** folder.


| Bug ID    | Pool | Feature | Related TC                             | Severity | Intended (SRS)                                            | Actual (observed)                                                              |
| --------- | ---- | ------- | -------------------------------------- | -------- | --------------------------------------------------------- | ------------------------------------------------------------------------------ |
| BUG-02-01 | A    | FR-02   | DT-02-02                               | Medium   | Email field uses `type="email"`; invalid format blocked   | Email field accepts `notanemail`; form submits without HTML5 email validation    |
| BUG-02-02 | A    | FR-02   | DT-02-07, BV-02-02                     | High     | Account locks after **3rd** consecutive failed login      | Account does not lock on the 3rd failure; lock timing does not match SRS       |
| BUG-02-03 | A    | FR-02   | DT-02-09, BV-02-04, BV-02-05, BV-02-06 | High     | Lockout duration is **30 seconds**                        | Login still rejected after 30 s; lockout lasts longer than the specified 30 s    |
| BUG-02-04 | A    | FR-02   | DT-02-08, DT-02-10                     | Medium   | Lockout error message shown to the user                   | UI shows generic “Đăng nhập thất bại…”; lockout reason is not displayed          |
| BUG-08-01 | B    | FR-08   | DT-08-02                               | High     | Only logged-in users may checkout (guest blocked)         | Guest user can open checkout and proceed without being blocked                 |
| BUG-19-01 | C    | FR-19   | DT-19-04, BV-19-02                     | High     | Admin cannot delete their own currently logged-in account | **Xóa** on the admin row succeeds; own account is deleted with no error          |
| BUG-05-01 | D    | FR-05   | DT-05-04                               | Critical | Search keyword treated as literal text and shown safely   | Input `' OR '1'='1` triggers unsafe behaviour; keyword not handled as literal  |


**Summary by pool:** Pool A — 4 bugs (9 failed TCs) · Pool B — 1 bug (1 failed TC) · Pool C — 1 bug (2 failed TCs) · Pool D — 1 bug (1 failed TC) · **Total: 7 bugs from 13 failed TCs.**


---

## 8. Test Execution Summary


| Feature   | Domain TCs | BVA TCs | Executed | Passed | Failed (bug found) | Not executed |
| --------- | ---------- | ------- | -------- | ------ | ------------------ | ------------ |
| FR-02     | 10         | 8       | 18       | 9      | 9                  | 0            |
| FR-08     | 5          | 4       | 9        | 8      | 1                  | 0            |
| FR-19     | 5          | 4       | 9        | 7      | 2                  | 0            |
| FR-05     | 7          | 5       | 12       | 11     | 1                  | 0            |
| **Total** | **27**     | **21**  | **48**   | **35** | **13**             | **0**        |


*A **Failed** result means the SUT does not match the intended SRS behaviour — file a bug report. **13** failed TCs map to **7** unique bugs above.*

---

## 9. References

- EShop System Requirements Specification: `eshop-sut/README.md`
- EShop API specification: `eshop-sut/api_specification.md`
- ISTQB Foundation Level Syllabus (latest edition).
- Hardman, P. (2025). *A Post-AI Learning Taxonomy.*
- Fuster Rabella, M. (2025). OECD Education Working Paper No. 338.
- Anthropic (2025). *Building Reliable AI Test Agents.*
- EShop SUT repository: [https://github.com/ttbhanh/eshop-sut](https://github.com/ttbhanh/eshop-sut)

---

## Appendix

- **AI Audit Report:** `ai-audit-report.md`
- **AI Critique:** `ai-critique.md`
- **Git commit log:** `git-commit-log.txt`

