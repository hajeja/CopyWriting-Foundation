# CopyWriting Foundation

Public repository for Astro Product Copy Foundation, organized by **domain**. Files here supply guideline data; GitHub changes do **not** automatically update the Chrome Extension or Figma Plugin.

## Domain configs for testing

| Domain | Current active reference | Status |
| --- | --- | --- |
| Supplier | [Supplier v0.3.1](domains/supplier/astro-copy-config-v0.3.1-supplier-terminology.json) | 13 approved + enabled Supplier guidelines for internal pilot (user decision after BPI discussion); not formal BPI policy |
| Buyer | [Buyer v0.2.0](domains/buyer/buyer-guidelines-v0.2.0-playbook-replacement.json) | 25 enabled; internal pilot only, not formal product/brand policy |
| Mitra | [Mitra v0.1.1](domains/mitra/mitra-guidelines-v0.1.1-pilot-approved.json) | 9 enabled; **approved for internal pilot** at user request, not formal policy |

Read the [Supplier](domains/supplier/README.md), [Buyer](domains/buyer/README.md), and [Mitra](domains/mitra/README.md) notes for sources, scope and known caveats.

Draft configs remain inactive: Buyer v0.2.0-playbook-draft and Mitra v0.1.0-research-draft are preserved for reference, **not** for runtime loading. Former Buyer and Mitra filenames are retained only as compatibility aliases for existing consumers; all new integrations must use the canonical versioned paths. Do not merge draft and active versions into the AI prompt.

## Shared versus domain rules

- **Global Foundation:** [canonical shared Global Foundation](global/astro-copy-global-foundation-v1.json) provides eight writing principles, formatting rules, component patterns, decision guardrails, and Goal-Aware/Style-Aware review instructions for **Supplier, Buyer, and Mitra**. Every runtime must explicitly load `global` from that file; never inherit another domain's guidelines, terminology, or audience rules. Supplier v0.3.1 temporarily keeps a legacy `global` mirror to avoid breaking existing consumers; it is not the source of truth.
- **Goal-aware review (Global):** `global.reviewInstructions` defines how an optional Copy Goal affects evaluation and rewriting. When a meaningful gap exists, describe it in existing Findings; allow purposeful rewrites but never invent behavior, destinations, promises, or business facts. Keep existing output format and do not force rewrites. The runtime must load this section explicitly; a GitHub-only change does not update deployed tools.
- **Style-aware review (Global):** The same optional field may contain an explicit style direction such as `buat lebih casual`. Treat it as a request for a meaningful, context-appropriate tone transformation (structure, cadence, wording), not just minor corrections. Style instructions must still respect business accuracy, domain terminology, component context and product tone. No new UI or output format is required.
- **Domain-specific Foundation:** exactly one selected domain at audit time. Do not combine Supplier, Buyer and Mitra rules or glossaries.
- **Project Memory:** business/project/feature context is separate from guidelines. It must not silently change Foundation or be assumed as formally confirmed knowledge.
- **Pilot approval:** Supplier, Buyer and Mitra rules are enabled for trials. This does not prove any business claim or current design-system convention. Re-validate specific rules with domain owners before production use.

## Copy intent, editorial examples and evaluation (pilot)

- **[Copy Intent Framework](global/copy-intent-framework.json)** (shared across all tribes) provides a structured *information checklist* for warnings, errors, requirements, success messages, announcements, confirmations and CTAs. It guides understanding and natural writing; it is **not** a rigid sentence template and is not an additional guideline approval.
- **[Supplier Editorial Examples](domains/supplier/editorial-examples.json)** stores three real historical BPI before/proposed cases: (1) Invoice–PO mismatch (positive with conditions), (2) successful Invoice total confirmation (positive), and (3) re-upload confirmation dropping the OCR deletion consequence (counterexample, never a gold-standard rewrite). Historical proposals are recorded verbatim; current Foundation and verified business facts take precedence. These examples are not approved final copy.
- **[Copy Quality Rubric](evaluation/copy-quality-rubric.json)** is an *offline evaluation tool* for accuracy, clarity, actionability, naturalness and guideline compliance. Business accuracy and Foundation compliance are proposed pilot quality gates; no runtime scoring UI or automated BPI sign-off is implied.
- For runtime audits, load the shared Copy Intent Framework as guidance and only the selected domain's appropriate editorial examples. Do not mix Supplier examples into Buyer or Mitra, and do not copy historical BPI wording blindly. Use the rubric for comparative evaluation, not for forced rewrites or made-up scores.

## Integration

- Resolve the canonical `global/astro-copy-global-foundation-v1.json#global` plus exactly one selected `domains.<tribe>` config for each review. Only domain guidelines, terminology, and audience-specific rules vary by tribe.
- Do not maintain separate copies of global review instructions in Buyer, Mitra, or Supplier configurations. The legacy Supplier global mirror is temporary compatibility only; remove after client migration and tests.

- The Chrome Extension should support both **Audit This Page** and **Manual Copy Check** (paste text from a sheet, choose a domain and review with AI). The older regex/context-menu checker is not a substitute for the manual AI mode.
- The user must select/confirm domain when no project can be detected. For manual paste, project context is optional; domain is required.
- Confirm actual runtime rules loaded, version, enabled guideline count and applicable context before auditing.
- Preserve current Supplier working behavior; implement multi-domain loading without breaking existing audits.

This repository is public. Never commit API keys, credentials, confidential transactional data, personal data, or other secrets. Review all new examples and source material for sensitive information before committing.
