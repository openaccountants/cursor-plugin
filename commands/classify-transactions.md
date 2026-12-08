---
name: classify-transactions
description: Classify bank statement transactions into accounting categories using jurisdiction-specific rules from OpenAccountants skills.
---

# Classify bank transactions

1. Ask the user for:
   - The bank statement or transaction list (CSV, PDF, or pasted text)
   - The jurisdiction (so we use the right chart of accounts + tax treatment)
   - The reporting period
   - The purpose: bookkeeping, VAT return, income tax prep, or all

2. Load the relevant skills via MCP:
   - Call `start({ intent: "Classify transactions for <purpose> for <confirmed period>", jurisdiction: "<code>" })` and open each exact slug returned with `get_skill({ slug })`
   - For further discovery (such as bookkeeping or chart-of-accounts skills), call `start` again with a refined `intent` (for example `"bookkeeping chart of accounts"`) and the same `jurisdiction`, then open the exact returned slugs with `get_skill({ slug })`. Do not construct a slug from the country code.
   - Call `get_skill` again with `sections` (array of integer index numbers from `section_index`) or `all_sections: true` if needed sections were not inlined. Check the fetched version's jurisdiction, applicable period, sources and approval label (`approved` vs `not_yet_approved`) before applying it.

3. For each transaction, output a row:
   - Date, description, amount
   - Category (using the jurisdiction's standard chart of accounts)
   - VAT code / box (if applicable)
   - Tax treatment (deductible / non-deductible / partial / reverse charge / etc.)
   - Confidence flag: classified-with-rules / uncertain / requires-human-review

4. Surface any **AUDIT FLASH POINT** items from the loaded skills.

5. Conclude with a summary table and recommend a qualified professional review the classification before it is used for filing. Cite each skill slug and its returned approval status (`approved` with named accountant, or `not_yet_approved`; describe a missing record as unconfirmed), plus any available version and review date. Attribute authorship and professional review separately, naming a reviewer only when an `approved` record identifies one. Include any booking link the skill footer includes; do not invent a reviewer or booking link.

Keep bank statements and identifiers out of MCP discovery requests. Do not call `share_with_openaccountants` or otherwise save or send the user's records or contact OpenAccountants unless the user explicitly asks.
