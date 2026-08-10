# Asset provenance

Every file in this directory is copied from a committed artifact in the private FACCS source repos, or captured from a local run of the committed test suite. Nothing here is mocked up for the showcase. Sanitization performed: none of the files were edited, except the terminal capture, which had ANSI control sequences and in-progress duplicate lines stripped for readability.

## run-p_1gZ5VwK2a-/

Source: private repo `ai-FACCS` (FACCS AI News Branch), directory `out/p_1gZ5VwK2a-/`, committed in commit `b2c1038` ("Initial commit: FACCS AI News Pipeline", 2026-01-31). This story ran the full pipeline on 2026-01-31 and was approved by QA ("All 25 quality checks passed"). The synthesizer output for this run records "LLM fallback: LLM not configured", showing the deterministic fallback path in a real run.

| File | Original path |
|------|---------------|
| `headline_card.svg` | `out/p_1gZ5VwK2a-/visual/headline_card.svg` |
| `bullet_card_1.svg` | `out/p_1gZ5VwK2a-/visual/bullet_card_1.svg` |
| `bullet_card_2.svg` | `out/p_1gZ5VwK2a-/visual/bullet_card_2.svg` |
| `bullet_card_3.svg` | `out/p_1gZ5VwK2a-/visual/bullet_card_3.svg` |
| `instagram_carousel.md` | `out/p_1gZ5VwK2a-/packaging/instagram_carousel.md` |
| `tiktok_script.txt` | `out/p_1gZ5VwK2a-/packaging/tiktok_script.txt` |
| `audit_summary.json` | `out/p_1gZ5VwK2a-/final/audit_summary.json` |

The SVG cards are placeholder assets generated entirely by the pipeline (shapes and text only, no third-party imagery). Headline text on the cards is a truncated factual news headline sourced from the DeepMind blog RSS feed; short headlines are retained as factual metadata.

## run-WtrpGtDsJuJD/

Source: private repo `ai-FACCS`, directory `out/WtrpGtDsJuJD/`, committed in commit `91c6dfc` ("Add visual pipeline with AI upscaling and unique images per slide", 2026-02-02). This story ran the full pipeline on 2026-02-02 and was approved after one revision.

| File | Original path |
|------|---------------|
| `audit_summary_excerpt.json` | `out/WtrpGtDsJuJD/final/audit_summary.json` (excerpt, see below) |
| `qa_output.json` | `out/WtrpGtDsJuJD/qa/output.json` (unedited) |
| `manifest.json` | `out/WtrpGtDsJuJD/visual/manifest.json` (unedited) |

The four PNG cards this manifest describes are NOT included in this showcase: they composite photographs and logos sourced from the public web, and the rights to republish those images are not held. The manifest is included as evidence of the SHA-256 artifact records (each asset entry carries its hash, size, dimensions, and generation timestamp).

About the excerpt: the original `audit_summary.json` also contains a seventh stage entry named `publisher`, produced by code in the local working tree that was never committed to the repo. Because that stage is not part of the committed source, the excerpt keeps only the six committed pipeline stages. Stage entries that are present were not altered. The `_note` field inside the file repeats this.

Note on check counts: this run's QA output records 28 passed checks while the committed QA agent registers 25 checks. The run was executed from a local working tree slightly ahead of the committed source. The showcase README cites the committed count of 25.

## terminal/

All four files were captured 2026-08-10 with `script(1)` on a copy of the committed `ai-FACCS` repo, on Node 20 after `npm ci`, with no API keys set. Sanitization for all captures: ANSI control sequences, spinner frames, and blank lines stripped; content otherwise unedited.

`unit-tests.txt`: command `npx vitest run --exclude "tests/integration/**"`. This runs only the offline unit tests; the excluded integration suite fetches live RSS feeds. No external services were called during the test run.

`live-run.txt`: command `npm run faccs:run` (story `1JNZlW_q7_yW`). The scanner fetched live public RSS feeds and the visual stage searched public image sources; no LLM, image, or upscaling API keys were configured, so the log shows each integration being skipped and the deterministic fallback paths running instead. The run ended in a real QA rejection after the bounded revision loop reached its limit of 3 (revisable checks `bullet_point_length` and `platform_hashtag_count` kept failing without an LLM to rewrite the draft). The images the visual stage sourced from the web are not included in this showcase.

`audit-show.txt`: command `npx tsx src/cli/index.ts show -s 1JNZlW_q7_yW`, the CLI audit view of that run.

`audit-hashes.txt`: a `sqlite3` query over the audit database (`stage_runs` table) for that run, showing the first 16 hex characters of the input and output SHA-256 hash recorded for each of the 18 stage executions.
