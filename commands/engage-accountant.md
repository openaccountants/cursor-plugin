---
name: engage-accountant
description: Connect the user with a verified accountant in their jurisdiction for review or formal engagement.
---

# Engage a verified accountant

OpenAccountants provides tax and accounting skills and AI tooling. For anything that requires liability, sign-off, or formal advice, the user needs a human accountant.

This command offers contact information by default; it does not send a working paper or contact anyone unless the user explicitly asks.

1. Ask the user the jurisdiction(s) involved and a one-line summary of what they need (return review, tax planning, formation, payroll setup, etc.).

2. Point the user to published accountants for that jurisdiction:
   - Direct them to `https://www.openaccountants.com/network` for current published listings
   - Skill authorship or a professional review of one skill version is not evidence that someone is available or licensed for every service.

3. Hand off to the booking flow or (only if explicitly requested) submit a paid review request:
   - The central Calendly link is `https://calendly.com/openaccountants-info/30min`
   - The booking team routes the user to an appropriate accountant
   - Only if the user explicitly asks to request paid accountant review or work via MCP, call `share_with_openaccountants` with `request_review: true`, `note`, `working_paper`, `jurisdiction`, `scenario` and `contact_email` (plus optional `contact_name`, `skill_slug`, `tax_year`). Confirm consent and terms before calling: the initial call is free, while accountant work is paid with the fee agreed first.

4. Tell the user clearly:
   - This skill / chat does not create a client–accountant relationship
   - No liability attaches to anyone until you and the chosen accountant sign a formal engagement
   - The verified accountants list at `/network` is the source of truth for who's licensed in which jurisdiction

Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or send the user's records unless the user explicitly asks and confirms the details.
