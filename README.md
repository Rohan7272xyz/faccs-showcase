# FACCS: Fully Automated Content Creation System

FACCS is an MVP content pipeline that turns raw AI news signals into platform-ready social media packages through a six-stage agent assembly line with kill gates at every stage, a bounded revision loop, and a SHA-256 immutable audit trail.

> Public case study; the original source repository remains private.

---

## Role

- **Author:** Rohan Anand ([Rohan7272xyz](https://github.com/Rohan7272xyz))
- **Title:** Creator and sole developer
- **Dates:** January 31, 2026 to February 23, 2026 (from git history: the pipeline repo spans Jan 31 to Feb 2, 2026; the consolidated monorepo spans Feb 3 to Feb 23, 2026. Every commit in both repos has a single author.)
- **Responsibilities** (each traceable to commits and files in the private repos):
  - Designed and implemented the six-stage pipeline: scanner, filter, synthesizer, visual, packaging, QA (`src/agents/`, `src/runner/`).
  - Built the two orchestration layers above the stages: a CEO orchestrator for policy validation, daily publish caps, and final publication veto, and a Branch PM orchestrator for story acceptance (`src/orchestrator/ceo.ts`, `src/orchestrator/branch-pm.ts`).
  - Built the policy engine: global policy plus branch policies that may only tighten, never weaken, the global rules (`config/global_policy.json`, `config/branches/ai_news.json`, `src/services/policy/`).
  - Built the immutable audit trail: SQLite tables for stage runs, decisions, artifacts, and a single-story pipeline lock, with SHA-256 hashes recorded for every stage input, output, and generated file (`src/services/audit/`, `src/services/database/schema.ts`, `src/services/filestore/`).
  - Built a provider-agnostic LLM client (OpenAI or Anthropic, selected by environment variable) with a deterministic fallback path (`src/services/llm/client.ts`, `src/agents/synthesizer.ts`).
  - Built source fetching with RSS parsing, Playwright scraping, and a circuit breaker (`src/services/fetchers/`).
  - Wrote the test suite: 227 offline unit tests across 14 files, plus a live-RSS integration suite (`tests/`).
  - Consolidated the system into a monorepo with a posts module, a Python video (reels) module, a Next.js dashboard, and shared tooling (FACCS-Pipeline repo, Feb 2026).

---

## Demo

Real artifacts from committed pipeline runs are in [`assets/`](assets/), with per-file provenance in [`assets/SOURCES.md`](assets/SOURCES.md).

- **Terminal recording:** [`assets/terminal/unit-tests.txt`](assets/terminal/unit-tests.txt) is a `script(1)` capture of the committed test suite running fully offline (no API keys, no network calls): 14 test files, 227 tests, all passing in 582ms. It covers the revision loop, replay determinism, QA gate, policy merging, contracts, and orchestrator behavior.
- **Generated visuals:** [`assets/run-p_1gZ5VwK2a-/`](assets/run-p_1gZ5VwK2a-/) contains the four SVG placeholder cards a real January 31, 2026 run generated for an approved story, plus its Instagram carousel markdown, TikTok script, and final audit summary.
- **Not included:** later runs rendered PNG cards that composite images sourced from the public web. Those images are third-party content, so the PNGs are not republished here. The JSON manifest with their SHA-256 records is included instead (`assets/run-WtrpGtDsJuJD/manifest.json`).
- **Live pipeline run, rejection path:** [`assets/terminal/live-run.txt`](assets/terminal/live-run.txt) is a `script(1)` capture of a full live run on August 10, 2026, with no API keys configured. The scanner fetched live RSS feeds, the synthesizer used its deterministic fallback, and QA sent the story back to the synthesizer three times (failing checks: `bullet_point_length`, `platform_hashtag_count`) before the `revision_limit` check failed closed and rejected the story. This is the kill gate and the bounded revision loop working on real data.
- **Audit trail of that run:** [`assets/terminal/audit-show.txt`](assets/terminal/audit-show.txt) is the CLI audit view for the rejected story (full stage history with per-stage decisions, rationale, timing, and artifact paths), and [`assets/terminal/audit-hashes.txt`](assets/terminal/audit-hashes.txt) shows the SQLite `stage_runs` rows for it: 18 stage executions across four QA cycles, each with input and output SHA-256 hashes recorded.

---

## Architecture

Verified against the committed source: the pipeline has **six stage agents** (`StageNameSchema` in `src/contracts/common.ts` enumerates exactly `scanner, filter, synthesizer, visual, packaging, qa`; `src/agents/` contains one agent per stage). Two orchestrator layers (CEO and Branch PM) sit above the stages; they govern rather than execute content work. The later monorepo's posts module extends this to seven stages by adding a `publisher.ts` agent, which remained incomplete.

```mermaid
flowchart TD
    CEO["CEO orchestrator: validate branch policy, check daily publish cap"] -->|approve| SCAN
    CEO -->|veto| REF["Run refused"]

    SCAN["1. Scanner: fetch signals from whitelisted RSS and scraped sources"] -->|candidates| FILT
    SCAN -->|"kill gate: no viable signals"| HALT["Pipeline halted, story rejected"]
    FILT["2. Filter: score, rank, dedupe against recent URLs"] -->|selected candidate| SYNTH
    FILT -->|"kill gate: nothing qualifies"| HALT
    SYNTH["3. Synthesizer: LLM-first draft, deterministic fallback"] -->|editorial draft| VIS
    SYNTH -->|"kill gate: draft validation fails"| HALT
    VIS["4. Visual: render headline and bullet cards"] -->|asset manifest| PACK
    VIS -->|"kill gate: assets missing"| HALT
    PACK["5. Packaging: Instagram carousel, TikTok script"] -->|platform packages| QA
    PACK -->|"kill gate: format fails"| HALT
    QA["6. QA kill gate: 25 policy-registry checks"] -->|approve| CEO2["CEO publication check"]
    QA -->|"revise, max 3: jump back to target stage"| SYNTH
    QA -->|reject| HALT
    CEO2 -->|approve| DONE["Approved package plus final audit summary"]
    CEO2 -->|"veto: cap reached during run"| HALT

    subgraph AUDIT["Immutable audit trail: SQLite plus per-story JSON snapshots"]
      DB[("stage_runs: SHA-256 input and output hashes, timestamps<br/>decisions: continue, halt, approve, revise, reject, with rationale<br/>artifacts: file path, SHA-256, size<br/>pipeline_lock: one story at a time")]
    end
    SCAN -.log.-> DB
    FILT -.log.-> DB
    SYNTH -.log.-> DB
    VIS -.log.-> DB
    PACK -.log.-> DB
    QA -.log.-> DB
```

Gate mechanics, as implemented in `src/runner/runner.ts` and `src/agents/qa.ts`:

- Every stage returns a decision; `halt: true` at any stage rejects the story immediately.
- Every stage input and output is validated against Zod contracts; a contract violation fails closed (the run ends in `error`, logged to the audit trail).
- QA runs 25 registry-defined checks (bans, caps, source rules, editorial rules, quality gates, platform limits, frame checks). Checks whose registry entry has no revise target (banned phrases, duplicates, publish caps) cause hard rejection. Revisable failures send the pipeline back to the failing stage, at most 3 times, then automatic rejection.
- On QA approve, the CEO re-checks the publish cap and can still veto before the final manifest is written.

The audit-record write path (excerpt from `src/services/audit/index.ts`):

```ts
logStageCompleted(
  runId: string,
  outputHash: string,
  decision: 'continue' | 'halt',
  rationale: string
): void {
  const run = this.db.getStageRun(runId);
  if (!run) {
    throw new Error(`Stage run not found: ${runId}`);
  }
  this.db.completeStageRun(runId, 'completed', outputHash);
  this.db.recordDecision(run.story_id, run.stage_name, decision, rationale);
}
```

Every artifact record carries its hash (excerpt from the same service):

```ts
recordArtifact(storyId, stageName, artifactType, file: StoredFile): void {
  this.db.recordArtifact(
    storyId, stageName, artifactType,
    file.path, file.sha256, file.sizeBytes
  );
}
```

---

## Significant technical decisions

All five are evidenced directly in the committed code.

1. **Fail closed, everywhere.** Every stage boundary is a Zod contract; validation failure raises `ContractViolationError` and ends the run as an error rather than continuing on partial data (`src/runner/runner.ts`). Rejection is the default posture: the README's stated design principle is "Rejection is default".
2. **Policy as data, not code.** The QA agent enforces only checks that map to an explicit policy registry (`QA_CHECK_REGISTRY` in `src/contracts/policy-schema.ts`); the file header states "NO ad-hoc logic. Every check maps to QA_CHECK_REGISTRY." Branch policies are validated so they can only add stricter constraints on top of the global policy, and the merged policy snapshot is stored per story run.
3. **SHA-256 audit trail on both sides of every stage.** Inputs and outputs are hashed before and after execution, snapshots are written to per-story directories, and each generated file is recorded with path, hash, and size in SQLite. Approved runs additionally get a `final/audit_summary.json` reconstructed from the database.
4. **LLM-first with a deterministic fallback.** The synthesizer tries a provider-agnostic LLM client (OpenAI or Anthropic via `LLM_PROVIDER` and `LLM_API_KEY` environment variables, single request, no retries) and falls back to deterministic text generation when the LLM is unconfigured or fails, recording the fallback reason in the stage output. A real committed run artifact shows this working: the January 31 run's synthesizer output records `"LLM fallback: LLM not configured"` and still passed QA.
5. **Determinism as a testable property.** A DB-backed lock allows only one story in flight; a `replay` command re-runs stages from stored input snapshots and compares SHA-256 output hashes, logging a non-determinism event on mismatch (`src/runner/runner.ts`, `tests/replay.test.ts`).

---

## Tech stack

**Pipeline (ai-FACCS repo, and posts module of the monorepo):**
TypeScript (ESM) on Node.js 20, Zod contracts, better-sqlite3, Commander CLI, rss-parser plus Playwright for source fetching, SVG and HTML-template card rendering, Vitest.

**Consolidated monorepo (FACCS-Pipeline repo), as documented in its README and module code:**

| Module | Purpose | Stack |
|--------|---------|-------|
| `posts/` | Carousel generator (the pipeline above, extended with a publisher stage) | TypeScript, Node.js |
| `reels/` | Video processing: boundary detection, watermark handling, recaptioning, upscaling | Python, PyTorch, Flask, ffmpeg |
| `dashboard/` | Web dashboard for pipeline control and status | Next.js 16, Supabase |
| `tools/` | Visual utilities (pixel-perfect matching) | TypeScript, React |
| `shared/` | Cross-module types (placeholder) | TypeScript |

---

## Evidence it worked

Everything below is a committed artifact in the private repos; sanitized copies are in [`assets/`](assets/).

- **Eight committed pipeline run directories** under `out/`, each with per-stage `input.json` and `output.json` snapshots. Five of the eight contain a `final/audit_summary.json`, which the runner writes only on QA approval.
- **A full approved run from January 31, 2026** (story `p_1gZ5VwK2a-`): scanner found live DeepMind blog candidates, QA reported "All 25 quality checks passed", and the run produced SVG cards, an Instagram carousel, and a TikTok script. Copies: `assets/run-p_1gZ5VwK2a-/`.
- **A full approved run from February 2, 2026** (story `WtrpGtDsJuJD`): headline "Google just expanded AI's competitive proving ground", one revision recorded before approval (`revision_limit` check: 1 revision, limit 3), PNG cards rendered at 1080x1080 with SHA-256 hashes recorded per asset. Copies: `assets/run-WtrpGtDsJuJD/`. (This run's QA output shows 28 checks; it ran from a working tree slightly ahead of the committed 25-check registry. Details in `assets/SOURCES.md`.)
- **227 offline unit tests passing** in the committed test suite, captured in `assets/terminal/unit-tests.txt`.

No audience, engagement, or revenue metrics existed for this project, and none are claimed.

---

## Status and limitations

**This is an MVP. It was not finished.** Stated plainly:

- **Publishing is incomplete.** The committed six-stage pipeline ends at QA with a ready-to-post package; it does not publish. The monorepo's posts module adds a seventh `publisher` agent and the reels module contains publisher services, but publishing never became a completed, supported feature.
- **Visual generation is incomplete.** The first commit renders placeholder SVG cards (they say "Placeholder" on the card). The second commit added web-image sourcing, compositing, and AI upscaling that produced PNG cards, but that path depends on images pulled from the public web and was still experimental when work stopped.
- **Single branch only.** The policy system is designed for multiple branches; only `ai_news` was implemented.
- **Known stale docs.** The private repo's README limitation list ("mock data", "no LLM integration") predates the second commit, which added real RSS fetching and LLM-first synthesis. This case study follows the code, not that list.
- **No scheduling or continuous operation.** Runs are manual CLI invocations; there is no cron, queue, or retry infrastructure.
- **Dashboard sync is MVP-stage.** The monorepo dashboard reads pipeline state through a Supabase sync that was still being set up per its sync guide.

---

Public case study; the original source repository remains private.
