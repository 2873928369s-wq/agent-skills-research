---
name: source-verification-gate
description: Verify citations, DOIs, links, quotes and figures against retrieved records before delivering research, a report or a reference list. Use after an AI drafted sources, when a link may point to the wrong item, or before submission. Not for formatting a bibliography or finding new sources.
---

# Source Verification Gate

Plausible is not verified. A source counts only when it was retrieved and its identifying details match what is cited.

## Rules
1. Never write a citation, DOI, URL, quote or figure from memory. Copy identifiers from a record you actually opened.
2. A resolving link alone proves nothing: title, author or publisher, and date must all match the claim being supported.
3. Open the relevant section, not just the landing page, and confirm it supports the exact sentence citing it.
4. Anything you cannot verify is labelled `UNVERIFIED` with the reason, never quietly kept or "fixed" by guessing a neighbouring identifier.
5. A failed lookup (network, rate limit, paywall) is `error`, not evidence the source is fake. Retry or report the gap.

## Procedure
1. List every cited item with its identifier (DOI, PMID, arXiv ID, URL) and the claim it supports.
2. Resolve each identifier in an authoritative index (Crossref, DataCite, OpenAlex, PubMed, arXiv, or the publisher's own page).
3. Classify each item: `verified`, `mismatch` (resolves to a different work), `not-found`, `retracted`, `unverifiable` (no identifier or title), or `error`.
4. For `mismatch` and `not-found`, search by exact title once; if no unambiguous match appears, treat as fabricated until proven otherwise.
5. Check retraction or correction notices for anything load-bearing.
6. Gate: deliver only when every load-bearing item is `verified`. Report the counts and every blocking item by name.

## Output
A table: item, identifier, status, what was checked, action needed. Then one line: gate pass or blocked, and why.
