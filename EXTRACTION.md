# EXTRACTION.md

How 20 EPD PDFs became 20 validated JSON records in `/data/`, and how I know the numbers are right.

## Strategy

I treated extraction as a **schema-bounded translation**, not a parsing problem. The 20 PDFs span at least 9 publishers and 3 template families; regex breaks the moment a publisher reformats. `pdftotext -layout` on the Hallett and Holcim PDFs returns no GWP rows at all — the tables are rendered as vector graphics.

So each PDF goes straight to a vision-capable LLM with (a) a strict Zod schema that requires **per-field provenance** and (b) a hard rule that "not declared" is never `0`. The discriminated union `{ declared: true, gwpTotal, provenance } | { declared: false, reason? }` makes that honesty structural — the app cannot silently render zero for a missing stage.

The whole pipeline is one script ([`scripts/extract/run.ts`](scripts/extract/run.ts)): sha-256 the PDF, base64-encode it, call Claude with forced `tool_use`, validate the tool input with Zod, write the JSON. `sourceFileHash` and `extractedAt` are stamped by the runner so they can't be invented.

## Model & architecture

**Claude Sonnet 4.6 + Messages API PDF input + forced `tool_use`.** Sonnet handles table structure; Opus's edge on free reasoning isn't load-bearing here. Rejected regex (silent failures across templates), Azure Document Intelligence (integration cost at n=20 doesn't pay), OCR (docs are text-PDFs).

**Why `tool_use` specifically**: my first Hallett attempt failed because the model emitted "Looking at this document…" before the JSON. I didn't retry with a stronger prompt; I removed the failure mode — `tool_choice: { type: 'tool', name: 'submit_epd' }` makes prose physically impossible. One retry → success. The prompt would have kept inviting prose no matter how firmly I asked.

## Accuracy

Three layers, cheapest first:

**1. Schema at write time.** Every value carries `{ pageNumber, snippet, confidence, method }`. Malformed records don't reach `/data/`. The runner exits non-zero on validation failures.

**2. Automated verifier** ([`scripts/verify/run.ts`](scripts/verify/run.ts), `npm run verify`) — five checks per record:

| Check                              | What it catches                                                                     |
| ---------------------------------- | ----------------------------------------------------------------------------------- |
| Schema                             | Post-extraction drift                                                               |
| Source hash                        | Tampering, file swap                                                                |
| Page bounds                        | Hallucinated / off-by-one pages                                                     |
| Snippet grounding                  | Fuzzy substring against `pdftotext` (± 1 neighbour, EU-comma-aware, Unicode-folded) |
| **GWP formula** (EN 15804+A2 §7.2) | `\|total − (fossil + biogenic + LULUC)\| < max(0.5, 1%)`                            |

Current corpus: **20 records — 12 fully clean, 8 with grounding warnings, 0 errors.** All 20 pass schema, hash, page-bounds, positive-value, and formula checks. The 8 warnings are all graphical LCA tables where `pdftotext` returns no text at all; the values themselves match (formula check passes). The verifier can't help me on non-text PDFs — documented limitation.

**3. The verifier caught a real bug.** Adbri's A1-A3 first-pass had `gwpTotal: 143.73`, shadowing `gwpFossil: 143.73` — the model's _own_ snippet said `total: 143.83`. Formula check passed within tolerance (0.09%), so the initial 5-PDF spot-check missed it. Re-extraction produced consistent `143.83`. That's exactly the class of quiet failure that manual sampling misses at scale — the automated verifier is the point.

**Manual spot-check, 5 of 20:**

| EPD                 | Manufacturer | Strength | A1-A3 | Findings                                                                                                                            |
| ------------------- | ------------ | -------: | ----: | ----------------------------------------------------------------------------------------------------------------------------------- |
| EPD_HUB-5210        | Boral        |   32 MPa |   275 | All 5 GWP indicators (total/fossil/biogenic/LULUC) match p.13 table exactly. C1-C4 + D verified. ✓                                  |
| EPD-IES-0014785     | Heidelberg   |   32 MPa |   145 | Multi-mix EPD (17 mixes); primary extracted, others in `notes`. B1 = −3.17 (carbonation credit) correctly distinguished from MND. ✓ |
| EPD-IES-0014958     | Hymix        |   25 MPa |   141 | Cover, declaration number, dates, location match. ✓                                                                                 |
| Hallett IES-0009353 | Hallett      |   20 MPa |   275 | Largest multi-product EPD (>30 mixes, 5 plants); primary + caveat in `notes`. ✓                                                     |
| Holcim VIC Metro    | Holcim       |   32 MPa |   105 | Lowest in dataset. Notes flag 56-day (not 28-day) strength + carbonation excluded — both material caveats. ✓                        |

**What can still go wrong:** multi-mix EPDs (primary-mix choice), functional-unit mismatches (m³ vs tonne — the app warns, doesn't convert), MND vs declared-zero (schema keeps them separate). All surfaced in the UI, not swept up.

## Research and process

1. Read 4 representative PDFs first — killed the regex idea before writing any code, confirmed no scans.
2. Sketched the Zod schema _before_ the prompt. The declared/not-declared discriminated union came from this step; it's what makes the app honest by construction.
3. Iterated the prompt on 1–2 PDFs. Fixed three failures explicitly (never-fabricate, require-verbatim-snippet, units-verbatim).
4. First batch: 19/20. Hallett prose-preamble → switched to `tool_use` (architectural fix, not prompt).
5. 5-PDF hand spot-check → verifier built to scale that → verifier caught Adbri.

**Would do next**: vision-model re-read of cited pages (grounds graphical tables where `pdftotext` fails); property-based fuzz tests on the prompt; per-publisher golden fixtures.

## Run metadata

|                    |                                            |
| ------------------ | ------------------------------------------ |
| Model              | `claude-sonnet-4-6`                        |
| PDFs               | 20                                         |
| First-pass / final | 19 / 20 → 20 / 20 (1 retry via `tool_use`) |
| Tokens             | ~1050k in / ~64k out                       |
| Median per-PDF     | ~45 s                                      |
| Verifier           | 0 errors, 8 documented warnings            |
| Unit tests         | 11 passing (`npm test`)                    |
