# AI Critique

> **HW02 — Domain Testing on EShop** (Mandatory — 200–300 words)

---

## Critique

The most serious mistake the AI made was treating the **implementation as the oracle** instead of the SRS. For FR-02 it wrote expected results from source code (`login_attempts + 2`, a three-minute lock) rather than the specification (+1 per failure, 30-second lockout). For FR-08 it accepted an editable `total_amount` and bundled coupon rules from another feature into checkout. For FR-19 and FR-05 it modelled API endpoints—admin delete by arbitrary `:id`, product detail by `id`—without checking what the UI actually exposes. Several partitions were therefore incomplete or untestable: lockout messages hidden in the web UI, non-existent user IDs with no delete button, product IDs never shown on the mobile list, and FR-06/FR-07 cases wrongly placed under FR-05.

The AI missed these issues because my early prompts asked it to explore the codebase and generate test cases quickly, without requiring that every expected result come from `README.md` only, that each section stay within its own FR, or that cases be limited to UI-reachable actions. It naturally read `server.js` and full page flows, conflated related features, and documented bugs as if they were intended behaviour.

From this assignment I learned that AI is a useful assistant for partitioning inputs and drafting tables, but it must not replace human judgement. The tester must supply the oracle (the SRS), the feature boundary, and the execution context (UI vs API). I now treat AI output as a first draft: review against the specification, remove out-of-scope cases, and execute tests to confirm actual behaviour. A disciplined prompt—"intended only, this FR only, UI-reachable only"—produces far better collaboration than a generic "design test cases for this feature."
