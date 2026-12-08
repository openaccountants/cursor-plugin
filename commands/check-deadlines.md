---
name: check-deadlines
description: List upcoming tax filing and payment deadlines for a specific jurisdiction and taxpayer profile.
---

# Check upcoming tax deadlines

1. Ask the user:
   - Jurisdiction
   - Taxpayer profile (sole prop / freelancer / company / employer / non-resident)
   - Window (this month / this quarter / this year), resolved to exact dates

2. Load relevant deadlines and deadline-bearing skills via MCP:
   - Call `get_deadlines({ jurisdiction: "<code>", horizon_days: <days> })` for filing and payment deadlines and recurring filing rhythms
   - Call `start({ intent: "Check filing and payment deadlines for <taxpayer profile> during <confirmed date window>", jurisdiction: "<code>", taxpayer_type: "<profile if applicable>" })` to find relevant skills (annual return, estimated tax, VAT/GST, and payroll if employer)
   - Call `get_skill({ slug })` for each exact slug returned by `start`, and call `get_skill` again with `sections` (integer index array from `section_index`) or `all_sections: true` if needed sections were not inlined. Check the fetched version's jurisdiction, applicable period, sources and approval label (`approved` vs `not_yet_approved`) before applying it.

3. Produce a chronological deadline calendar:
   - Date
   - What's due (return / payment / form)
   - Form name / number
   - Penalty for late filing/payment, only when the fetched sources support it
   - Source skill slug (so the user can drill in)

4. Highlight any deadlines within the next 30 days as `URGENT`.

5. Call out jurisdiction-specific quirks the skills flag (e.g. CA 30/40/0/30 estimated tax schedule; PA Act 32 PSD codes; NY MFI corporate first installment).

6. Cite each skill slug and its returned approval status (`approved` with named accountant, or `not_yet_approved`; describe a missing record as unconfirmed), plus any available version and review date. Attribute authorship and professional review separately, naming a reviewer only when an `approved` record identifies one. Do not invent a reviewer or booking link.

7. If the user wants a verified accountant to handle filings, include any booking link from the skill footer.

Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or otherwise save or send the user's records or contact OpenAccountants unless the user explicitly asks.
