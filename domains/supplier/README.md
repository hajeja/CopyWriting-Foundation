# Supplier Copy Foundation

This folder contains the Supplier-domain configuration for Astro Product Copy Foundation. The repository also supports future domain foundations for Mitra and Buyer.

## Current configuration

- **File:** [astro-copy-config-v0.3.1-supplier-terminology.json](./astro-copy-config-v0.3.1-supplier-terminology.json)
- **Version:** `0.3.1-pilot-approved`
- **Status:** Thirteen Supplier guidelines enabled for internal pilot by user decision (29 Nov 2026); **not formal BPI policy**
- **Canonical domain:** `supplier` (normalize legacy `vendor` domain selection to `supplier`)
- **Enabled Supplier guidelines:** 13 approved items, selected by `reviewStatus === "approved" && enabledForPilot === true`

The **canonical Global Foundation** (principles, formatting rules, component patterns, guardrails and review instructions) is now [shared across all tribes](../../global/astro-copy-global-foundation-v1.json). This Supplier JSON retains an identical legacy global mirror temporarily for plugin/extension compatibility. Supplier-specific guidance includes:
- Supplier guidelines, applicability, approval states, and exceptions
- Supplier glossary and terminology guidance (13 of 14 terms approved for internal pilot; e-Meterai remains pending)

## Important behavior

- In user-visible Supplier-domain copy, prefer **Supplier** over **Vendor** and **Seller** regardless of target user (including internal users). Flag terminology violations without automatically changing original source text.
- **Invoice–PO amount mismatch (6 Dec 2026):** when a Supplier Invoice value differs from the corresponding Astro-issued PO value, request **Surat Pernyataan**, not **Surat Konfirmasi**. Flag use of Surat Konfirmasi in this verified scenario; mention `Upload` and an available template only when supported by the actual flow. Do not generalize this substitution to other discrepancies or document types.
- **Supplier-only conventions (6 Dec 2026):** use `Upload` (not `unggah`/`mengunggah`/`diunggah`) and `Download` (not `unduh`/`mengunduh`/`diunduh`) for file actions; do not embed decorative emoji directly in UI text. Separate UI icons remain allowed. These are active for internal pilot only and do not apply to Buyer or Mitra.
- For Supplier pilot, flag copy that **requires e-Meterai (digital-only)** unless the exact requirement was verified by Finance/product owner. Prefer neutral `meterai` / `bermaterai` where stamp duty itself is confirmed; do not assert a threshold or nominal amount without validation. This is a copy-review rule, not a statement that e-Meterai is legally prohibited. The `e-Meterai` glossary entry remains `needs_decision`.
- Never invent business rules, document requirements, consequences, or system behavior. Request missing material context.
- All thirteen current Supplier guidelines are enabled for this internal pilot. Keep each rule's applicability and business-context exceptions; no business facts are automatically approved.
- Review copy for clarity, accuracy, conciseness, and user action. A wording rewrite is not always necessary.
- Do not modify Figma layer names, code identifiers, or backend schema to enforce user-facing copy terminology.

## Historical BPI editorial examples (pilot)

[editorial-examples.json](./editorial-examples.json) contains three cases sourced from the original BPI feedback files. Two are positive references for clearer communication, while one is a **counterexample** showing how a shorter rewrite can drop the verified OCR deletion consequence. Historical BPI proposed copy is kept verbatim as source evidence, even where later terminology rules differ. Never treat any proposal as final approved copy, and never use a counterexample's proposed wording as the target rewrite. The [shared intent framework](../../global/copy-intent-framework.json) and [offline rubric](../../evaluation/copy-quality-rubric.json) are separate from Supplier domain guideline enforcement.

## Integration with Figma Plugin and Chrome Extension

1. Load the shared `global/astro-copy-global-foundation-v1.json#global` plus the relevant Supplier domain config into each tool's runtime (GitHub storage alone does not update a deployed plugin/extension).
2. Confirm the applicable `global` and `domains.supplier` objects actually reach the AI audit request.
3. Filter Supplier guidelines by approval and enabled status.
4. Keep the review instruction, context handling, and response schema consistent across tools.
5. Test with the Supplier Invoice trial page and known before/after examples before claiming parity.

**If the extension says "third Foundation JSON was not found":** inspect its source loader and expected filenames. Do **not** create placeholder JSONs or combine outdated v0.3 with v0.3.1 just to silence the message.

## Remaining review items

- All thirteen current Supplier guidelines are active for **internal pilot only**, by user decision after BPI discussion. This does not claim formal BPI sign-off.
- Historical BPI notes mention one rejected guideline but do not identify the row. Confirm the annotated review record before formal policy release.
- Glossary review: 13 of 14 terms approved for internal pilot (original 11 approved 1 Dec, Upload/Download added 6 Dec 2026); **e-Meterai remains pending**. Term approval does not validate undocumented business rules, document equivalence, or unconfirmed requirements.
- Validate plugin/extension behavior, security, publishing, and API-key handling independently.

This repository is public. Do not commit API keys, credentials, confidential Supplier data, personal data, or other secrets. Review historical examples and new source material for sensitive information before committing.
