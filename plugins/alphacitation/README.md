# AlphaCitation

Look up medicine evidence: approvals, authorised uses and labels, each traced to its source.

## What it does

An evidence layer for medicine claims. AlphaCitation checks regulatory approvals and authorised uses against the evidence governing each market and date, with traceable sources, material restrictions, and explicit uncertainty where the evidence cannot settle a claim.

An assistant connected to it takes three actions.

check_drug_approval answers "Is this drug approved here?" and "Is it approved for this use?", today or on a past date. It takes the medicine (brand or active substance), the market and, optionally, the use asked about in plain words with every qualifier, such as the age group, stage or combination. The answer gives the record it rests on, any material restriction and one next step: relay it, ask again later, read the label section named, follow the referral to the authority, or stop. The claim is always kept as asked: a use the record does not settle exactly is unresolved, never "not approved", and a nearby listed condition is named only as answering itself.

read_drug_label_fda_eu answers "What does the label say?": what a named product's FDA label or EU summary of product characteristics states on approved uses, dosage, contraindications, warnings, pregnancy or another named section, today or on a past date, in the label's own words with its section, version, date and address.

lookup_precedent_ruling answers "What was ruled in ACPREC-YYYY-NNNN?": one numbered AlphaCitation ruling on an evidence conflict, shown with the current record for its medicine, market and date. A ruling is not evidence and decides no claim today.

Read-only; no sign-in or key. Answers are regulatory information, not medical advice, and not an independent verification of the claim. It does not sell, supply or promote any medicine. The same lookup answers a plain HTTPS request at https://alphacitation.com/api/v1/reference/lookup, described by an OpenAPI document.

## Technical notes

- lookup_medicine_evidence, check_medicine_approval and check_drug_approval_fda_eu remain as unlisted compatibility aliases of check_drug_approval and answer exactly as it does.

## Connection

The plugin connects Antigravity to AlphaCitation's remote MCP server (Streamable HTTP; no sign-in or key required): https://alphacitation.com/api/v1/reference/mcp

## Example prompts

- Is Zepbound FDA-approved for obstructive sleep apnea?
- Is tirzepatide approved for weight management in the EU?
- What did Zepbound's FDA label say about its boxed warning on 15 January 2025?

## Data handling

The tool answers from public records: regulators' published records and, as references only, authorisation holders' own published labels. A call sends a medicine name, a market and, optionally, the use asked about, a date and a minimum age; it needs no account and no personal or health data about anyone. As the privacy policy (https://alphacitation.com/privacy, sections 1 to 3) states, each call is logged with its endpoint, time, outcome and response time, the software the caller declares, the country, the website it came from (domain only) and a tag that links one caller's calls within a single day; a call to the MCP server records the method and the tool it names, never the tool's arguments, and a call to the reference lookup also records the medicine, market, claim type and indication it names. Server logs hold the IP address, and the organisation that owns a registered network is recorded with its industry, never the organisation behind a home or mobile connection.

## Links

- Website: https://alphacitation.com/reference
- Documentation: https://alphacitation.com/reference#mcp
- Privacy policy: https://alphacitation.com/privacy
- Terms: https://alphacitation.com/terms
