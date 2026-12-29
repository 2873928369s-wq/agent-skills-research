---
name: dataset-discipline
description: Prepare and combine datasets without silent corruption - define the unit of analysis, treat IDs as a contract, declare merge cardinality, keep raw data immutable, protect personal data, and log every drop. Use before merging files, building a panel or master dataset, cleaning data for analysis, or debugging a merge that changed row counts.
---

# Dataset Discipline

Most data mistakes are silent changes of meaning: the unit of observation shifts, an ID stops being unique, a merge multiplies rows. This skill makes each of those explicit and checked.

## Principles
1. **Unit of analysis first, code second.** State what one row is (person, firm-year, order) and assert the key is unique before anything else.
2. **IDs are a contract.** Unique, non-missing, immutable, type-stable, documented. If it can be missing or change between waves, it is not an ID.
3. **Merge cardinality before merging.** Declare 1:1, m:1 or 1:m and the match key; inspect non-matches. A many-to-many merge is a design error - redesign instead.
4. **Raw is immutable.** Raw files are write-once; every transformation writes a new file. Re-running from raw reproduces the result.
5. **Personal data stays separated.** Names, contact details, exact locations and ID numbers never enter analysis files, logs or version control; analyse the de-identified version.
6. **Every drop is logged** with a reason and row counts before and after.

## Pre-flight
Confirm and write down: unit of analysis and key, cross-section or panel, where IDs come from and whether they are stable across sources, whether personal data is present, and the goal of this step (master dataset, merge, reshape, sample construction, de-identification).

## Procedure
1. Profile each input: rows, columns, key uniqueness, missing keys, duplicates.
2. For each merge, record cardinality, key, matched / left-only / right-only counts, and assert the expected row count afterwards.
3. When changing the unit (collapse, reshape, aggregate), state which rows combine and how, and check totals before and after.
4. Keep one master dataset per unit of analysis; everything else derives from it.
5. Finish with a short data log: inputs, transformations, drops with counts, final row count and key check result.
