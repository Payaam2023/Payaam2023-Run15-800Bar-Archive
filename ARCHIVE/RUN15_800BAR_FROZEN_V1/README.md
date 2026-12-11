# RUN15_800BAR_FROZEN_V1

Verified backup copy of the Run15 800-bar combined timestamp window.

## Contents

- `raw_bars.csv`: exactly 800 chronological raw bars (499 before anchor, anchor, 300 after).
- `capture_metadata.json`: capture and combined-window metadata.
- `run15_source_records.json`: source-derived Run15 inventory, selection, effective-universe and render records.
- `backup_manifest.json`: anchor identity, source lineage, file sizes and Git blob SHA-1 integrity fingerprints.

## Source and anchor

- Source branch: `pm-20261210-modelc-combined-dataset-r1`
- Source commit: `f0ad97c183f42a02724abbc4b123cbac0f63a480`
- Anchor: Run15 / snapshot `1796650504431_5373`
- Anchor opening timestamp: 2026-12-07 13:30:00 UTC
- Cadence: 15 minutes; 800 rows; no timestamp gaps in the validated window.
- Provenance is retained per row; do not deduplicate by bar index.

## Handling rule

Treat this archive as the reference copy. Anyone needing to analyze, transform, annotate or otherwise modify the data must first create a separate copy or fork and work only on that derivative. Do not edit the reference files in place.

## Protection status

The backup is stored on a dedicated branch, separate from the evaluator feature branch. This does **not** by itself make the branch read-only. GitHub branch protection / ruleset enforcement has not been enabled; repository administrators or sufficiently privileged users may still change or delete it. The SHA fingerprints in the manifest allow integrity checks.
