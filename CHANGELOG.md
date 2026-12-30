# Changelog

## 0.1.3 - 2026-12-30

- Preserve cost units and explicit LLM opt-out, and reject non-finite values.
- Restore compatibility with the patched MCP 1.x SDK (`mcp>=1.30.0,<2`).

## 0.1.2 - 2026-08-29

Skill layer ships in-package (`skill/SKILL.md`). CLI `call <tool>` maps to the same MCP tool handlers.

## 0.1.1 - 2026-05-22
- Add `classify_brand_vs_nonbrand(search_term, brand_keywords)` returning `{label, matched, confidence, fuzzy}`. Multi-word brand keywords match adjacency only, punctuation is normalized, longer brands win when both match, and optional `fuzzy=True` accepts 1-edit typos on brands of length 5+.
- Exposes `classify_brand_vs_nonbrand` from package root.

## 0.1.0
- Initial release.
