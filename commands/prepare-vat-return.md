---
name: prepare-vat-return
description: Prepare a VAT, GST, or sales-tax return for a specific jurisdiction using OpenAccountants skills.
---

# Prepare a VAT / GST / sales-tax return

1. Ask the user which jurisdiction (e.g. Malta, UK, Germany, Italy, India GST, US-CA sales tax) and which period (e.g. `Q1 2025`, `January 2025`).

2. Use the OpenAccountants MCP tools to load the right skill:
   - `start({ intent: "Prepare the VAT/GST/sales-tax return for <confirmed period>", jurisdiction: "<ISO code>" })` to get the exact slugs to open; do not construct a slug from the country code
   - `get_skill({ slug: "<chosen slug>" })` to open each returned skill, calling `get_skill` again with `sections` (array of integer index numbers from `section_index`) or `all_sections: true` for parts not inlined
   - For EU jurisdictions, also load `eu-vat-directive` and `vat-workflow-base` where applicable, and call `validate_vat_number({ vat_number, country_code? })` for live VIES checks on EU 27 + `XI` counterparty VAT numbers (use `EL` for Greece)
   - Call `get_deadlines({ jurisdiction: "<ISO code>" })` for filing and payment deadlines and `compute({ engine, facts })` where a supported calculator engine applies (passing only user-supplied `facts` and `tax_year`)
   - Check the fetched version's jurisdiction, applicable period, sources and approval label (`approved` vs `not_yet_approved`) before applying it

3. Apply the loaded skill's classification rules to the user's transactions or invoices.

4. Produce a working paper showing:
   - Each transaction classified by VAT box / code
   - Box totals
   - Reconciliation against gross receipts
   - Deadlines and filing mechanics for the jurisdiction
   - Provenance footer, kept as the skill returns it
   - Each skill slug and its returned approval status (`approved` with named accountant, or `not_yet_approved`; describe a missing record as unconfirmed), plus any available version and review date. Attribute authorship and professional review separately, naming a reviewer only when an `approved` record identifies one.

5. Remind the user this working paper needs a qualified professional review before filing. Keep any booking link the skill footer includes; do not invent a reviewer or booking link.

**Out of scope** by default: cross-border OSS/IOSS (load the cross-border skills), margin schemes, partial exemption, VAT groups, capital goods scheme — unless the skill explicitly covers them.

Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or otherwise save or send the user's records or contact OpenAccountants unless the user explicitly asks.
