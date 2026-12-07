# AlphaCitation | Drug Approval & Label Verification

Verify drug approval, registration and approved-use claims by brand, market and date. Registration is checked against each market's own regulator record where one is held: the FDA's, the European Commission's and national registers, Health Canada's and the United Arab Emirates' among them. Approved uses are verified where the governing product information is held, US FDA labels and EU summaries of product characteristics among it. Each answer gives the regulator's source, with its section, version and date, every material restriction, and an explicit unresolved finding where the record does not settle the claim; where no record is held, it names the market's regulator as the route to verification.

**Look up medicine evidence.** AlphaCitation is an evidence layer for medicine claims: it checks regulatory approvals and authorised
uses against the evidence governing each market and date, with traceable sources, material restrictions, and explicit uncertainty
where the evidence cannot settle a claim. This MCP server is open: no sign-in, no key and no fee.

- MCP server URL (Streamable HTTP, no sign-in or key required): `https://alphacitation.com/api/v1/reference/mcp`
- Registry name: `com.alphacitation/reference`
- Documentation: https://alphacitation.com/reference#mcp

This repository holds no code. It holds this description, the Gemini CLI extension manifest, the Antigravity plugin manifest with its MCP server configuration and logo, and the licence for this text.

## What it answers

An assistant connected to it takes three actions.

`check_drug_approval` answers "Is this drug approved here?" and "Is it approved for this use?", today or on a past date. It takes:
- the medicine, by brand or active substance;
- the market;
- optionally, the use asked about, in plain words with every qualifier, such as the age group, stage or combination (left out, the
  question is whether the drug is approved at all);
- optionally, a date (today, UTC, if left out; never a future date).

The answer gives the record it rests on and its address, any material restriction, and what remains unresolved. Unresolved means the
claim could not be verified, never that the drug is not approved. Every answer names one next step: relay it, ask the same question
again later, read the label section named, follow the referral to the authority, or stop. The claim is kept as asked: a use that does not match
one listed condition exactly is unresolved, and a nearby listed condition is named only as answering itself, never in the claim's
place. Sending `"response": "compact"` returns only the claim, verdict, restrictions, source, date and next step, with a link to the
full evidence.

`read_drug_label_fda_eu` answers "What does the label say?": what a named product's FDA label or EU summary of product
characteristics states on approved uses, dosage, contraindications, the boxed warning, warnings, pregnancy or another named section,
today or on a past date, in the label's own words with its section, version, date and address.

`lookup_precedent_ruling` answers "What was ruled in ACPREC-YYYY-NNNN?": one numbered AlphaCitation ruling on an evidence conflict,
shown with the current record for its medicine, market and date. A ruling is not evidence and decides no claim today.

`lookup_medicine_evidence`, `check_medicine_approval` and `check_drug_approval_fda_eu` remain as unlisted compatibility aliases of `check_drug_approval` and answer exactly as it does.

## Connect it

**Claude (web or desktop):** Customize, then Connectors, then "+ Add" and "Add custom connector". Name it AlphaCitation, paste
`https://alphacitation.com/api/v1/reference/mcp` as the URL and add it. It needs no sign-in. On Team and Enterprise plans, an owner adds it under
Organization settings, then Connectors; members then connect it under Customize, then Connectors.

**Claude Code:**

```
claude mcp add --transport http alphacitation https://alphacitation.com/api/v1/reference/mcp
```

**VS Code with GitHub Copilot:** add this to `~/.copilot/mcp-config.json` (or to `.mcp.json` at the workspace root):

```json
{
  "mcpServers": {
    "alphacitation": { "type": "http", "url": "https://alphacitation.com/api/v1/reference/mcp", "tools": ["*"] }
  }
}
```

**Gemini CLI:**

```
gemini extensions install https://github.com/alphacitation/alphacitation-reference
```

**Google Antigravity (CLI, IDE or app):** install the plugin from this repository:

```
agy plugin install https://github.com/alphacitation/alphacitation-reference
```

Or add the server on its own: `agy mcp add --type http alphacitation https://alphacitation.com/api/v1/reference/mcp`. It needs no
sign-in or key. If Antigravity offers to authenticate this server, that is not needed: the server answers without sign-in or a key.

**ChatGPT (on the web, where your plan and workspace allow custom MCP servers):** go to chatgpt.com/plugins, choose the plus button,
then "Add custom MCP server". Name it AlphaCitation, paste the server URL above, choose no authentication and create it
as a plugin.

## Example prompts

- Is Zepbound FDA-approved for obstructive sleep apnea?
- Is Mounjaro registered in the United Arab Emirates?
- Is Rybelsus approved in Canada?
- Is tirzepatide approved for weight management in the EU?
- What did Zepbound's FDA label say about its boxed warning on 15 January 2025?

## Limits

- Read-only.
- Up to 240 requests an hour from one address; an optional free key raises the limit.
- One medicine, one market and one question per request. No listing, search or bulk access.
- The MCP server and the reference lookup are free and need no key. On Claim Check, a failed request, a failure of ours, a
  market outside the validated scope and an unresolved result with no qualifying source are never charged, and a retry with the same
  Idempotency-Key and body within 24 hours is never charged again.
- From 11 December 2026, many claims can be checked in one request with the paid claim check (`check_claims`, on the authenticated
  customer MCP server at `https://alphacitation.com/api/v1/mcp`), which has a free monthly allowance. This open server answers one
  claim per request.
- Answers are regulatory information, not medical advice.
- An answer is AlphaCitation's assessment of the record it cites, for one claim, market and date. It is not an independent verification
  of the claim.

The same lookup answers a plain HTTPS request at https://alphacitation.com/api/v1/reference/lookup, described by an OpenAPI document: https://alphacitation.com/api/v1/reference/openapi.json

## Links

- Documentation: https://alphacitation.com/reference#mcp
- Privacy policy: https://alphacitation.com/privacy
- Terms: https://alphacitation.com/terms

## Licence

The text of this README is licensed under CC BY 4.0 (see LICENSE). The service and its answers are governed by the terms at
https://alphacitation.com/terms and the open-interface terms at https://alphacitation.com/reference#limits.
