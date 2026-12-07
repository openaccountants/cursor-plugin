---
name: prepare-income-tax
description: Prepare an annual income tax return for an individual or entity using OpenAccountants skills.
---

# Prepare an annual income tax return

1. Ask the user:
   - Jurisdiction (e.g. Malta, UK, US Federal, US-CA, Germany, India, Brazil)
   - Entity type (individual / self-employed / partnership / company / trust)
   - Tax year (do not guess a missing year)

2. Use OpenAccountants MCP tools:
   - `start({ intent: "Prepare the <entity type> income tax return for <confirmed tax year>", jurisdiction: "<code>", taxpayer_type: "<entity type>" })` to get a plan with the list of skills needed
   - For each exact slug returned, call `get_skill({ slug })`
   - Check the fetched version's jurisdiction, applicable period, sources and approval label (`approved` vs `not_yet_approved`) before applying it, and call `get_skill` again with `sections` (array of integer index numbers from `section_index`) or `all_sections: true` for any parts not inlined
   - Use `compute({ engine, facts })` where a supported calculator engine applies (passing only user-supplied `facts` and `tax_year`), and `get_deadlines({ jurisdiction: "<code>" })` for filing and payment deadlines

3. Apply the loaded skills to the user's data (income, deductions, credits). Most income-tax skills carry worked examples — follow that structure.

4. Produce a working paper showing:
   - Income computation
   - Deductions and credits applied (cite the skill section)
   - Tax computation with brackets/rates
   - Estimated tax / safe-harbor analysis if applicable
   - Filing deadlines and forms
   - **AUDIT FLASH POINT** markers from the skill — surface them to the user
   - Provenance footer, kept as the skill returns it
   - Each skill slug and its returned approval status (`approved` with named accountant, or `not_yet_approved`; describe a missing record as unconfirmed), plus any available version and review date. Attribute authorship and professional review separately, naming a reviewer only when an `approved` record identifies one.

5. Always remind the user this working paper needs a qualified professional review before filing. Keep any booking link the skill footer includes; do not invent a reviewer or booking link.

Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or otherwise save or send the user's records or contact OpenAccountants unless the user explicitly asks.
