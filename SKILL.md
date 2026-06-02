---
name: proof-chain-builder
description: Execution skill for operational tasks. Stake a valid artifact at the scorer's surface early, climb proof gates in order, repair one owning layer per cycle, prove with the real runner, release only on read-back acceptance. Transferable hygiene for sysadmin, data, numerical, patch, and service work.
---

# Proof Chain Builder

Correct work is not the edit you intended. It is the state the scorer can read, run, and verify.

**Rule A:** No deliverable at the required path scores nothing. A structurally valid artifact there — even incomplete — beats absence or breakage.

**Rule B:** The harness inspects the workspace and runs real checks. Your closing message is not evidence.

**Rule C:** Treat turns as costly. When the ledger names the next gate and owner, repair — do not probe for comfort.

## Invariants (always on)

1. After every edit, a structurally valid artifact stays at the required path.
2. One cohesive owner change per cycle — no drive-by refactors.
3. Every repair ends with read-back plus the narrowest real check for that gate.
4. Never invent, modify, or skip provided checks.
5. Never report values you did not observe.

If three actions pass without a file at the required path, stop everything and **stake** now.

## Done When

All true after the last change:

1. Required artifact, output, service state, side effect, or cleanup exists at the exact consumer surface.
2. That state was read back, executed, or probed since the last edit.
3. The best available verifier accepts it.
4. Permissions, dependencies, neighbors, and cleanup remain intact.

If a check cannot run locally, keep the strongest valid result at the required surface and name the missing proof.

## Loop

```
ORIENT → STAKE → [ REPAIR → PROVE ] → RELEASE
                      ↑         │
                      └─────────┘
```

Each **REPAIR → PROVE** cycle:

1. Update ledger: `gate | evidence | owner | next change`
2. Fix the **earliest** failing gate only
3. Read back, run narrow check, widen if green
4. Repeat until all gates pass or resources end

| Phase | Finish when |
|-------|-------------|
| ORIENT | Contract, consumer, runner, pipeline, and owner are pinned from evidence |
| STAKE | Minimal valid artifact exists at the real scored path |
| REPAIR | One owner change targets the first failing gate |
| PROVE | Real runner output updates evidence for that gate |
| RELEASE | Final read-back plus acceptance check passes |

Most effort goes to REPAIR and PROVE. Stake before deep logic work.

## ORIENT

Cheap inspection first — not implementation:

```bash
pwd
ls -la
find . -maxdepth 3 -type f -not -path '*/\.*' | head -200
```

If the brief names paths, open those. If the output surface is unclear, search for `output`, `result`, `expected`, `save`, `write`, `path`, `format`, or `schema`.

**Never open a guessed path. Never re-read content already in context.**

Parallel sweep — extract:

- **Surface:** path, name, extension, format, schema, headers, ordering, casing, encoding, permissions, pinned literals
- **Result:** content, stdout, generated file, process state, response body, side effect, cleanup
- **Consumer:** parser, loader, generator, compiler, harness, validator, service, probe
- **Runner:** entry point, framework, reload, readiness, dependencies, lifecycle, teardown
- **Owner:** source, generator, include scope, config block, live process, endpoint, cleanup code
- **Precedents:** naming, formatting, imports, error handling from nearby working files

Install missing verifiers when practical. A visible failing check before deep work beats guessing. Trust failing assertions over memory. Stop orienting once you can stake.

### Pipeline (trace while orienting)

For each stage below, note **accepts / rejects / mutates / ignores**. Build for what survives all stages.

1. Authoring surface
2. Include, import, generation, packaging, transport, storage
3. Decode, parse, schema, type, permission, executable validation
4. Normalization: whitespace, escaping, line endings, ordering, casing, defaults, path resolution, numeric formatting, serialization
5. Runtime: start, reload, readiness, dependency, permission, side effect, cancellation, cleanup
6. Probe: test, harness, verifier, visible behavior

### Proof gates (fix in order)

| # | Gate | Question |
|---|------|----------|
| 1 | Path | Is the consumer reading the exact surface I changed? |
| 2 | Shape | Does it parse, compile, load, validate, and have correct permissions? |
| 3 | Scope | Does my edit surface own the observed state? |
| 4 | Normalization | Do downstream transforms preserve the intended form? |
| 5 | Runtime | Are dependencies ready, processes running, reloads done? |
| 6 | Logic | Do values, counts, order, filters, boundaries, transitions match the brief? |
| 7 | Cleanup | Are temp state, background work, and shared resources controlled? |

Later gate failures are often noise while an earlier gate is still broken.

## STAKE

Write the smallest structurally valid candidate **directly** at the consumer surface — not a scratch path moved later.

| Kind | Minimal stake |
|------|---------------|
| JSON object / array | `{}` / `[]` or schema-valid skeleton |
| CSV / tabular | exact header row |
| YAML / config | smallest accepted document in loaded scope |
| Source | declarations that compile with harmless bodies |
| Script | valid entry point with safe default behavior |
| Markdown | required front matter plus minimal body |
| Binary / archive | smallest valid container the format allows |

Read back immediately. If an edit breaks shape, restore validity before behavioral changes.

## REPAIR

Name the evidence that should move, then edit the **owner** of the earliest failing gate:

| Gate | Owner action |
|------|--------------|
| Path | Write, generate, or configure the observed path; fix loader include directory |
| Shape | Repair syntax, schema, encoding, compile error, executable form, permissions |
| Scope | Edit source not regenerated output; loaded config not inactive neighbor; live process not stale file |
| Normalization | Emit the form that survives every transform |
| Runtime | Validate subsystem, start or reload, wait for readiness, probe live behavior |
| Logic | Change only the named value, count, order, boundary, filter, grouping, transition |
| Cleanup | Close, join, isolate, or reset resource; await in-flight work before exit |

Match local conventions. Prefer controlled rewrite of a small owned artifact when line-patching preserves broken structure.

**Shell-sensitive content** (`$`, backticks, triple quotes, non-ASCII): write via direct file primitive and read back from disk — heredocs corrupt silently.

### Deliverables that must run later

- **Scripts:** every scored step lives inside the script; manual session work does not count
- **Patches:** from correct repo root; diff applies cleanly to unmodified tree
- **Binaries:** build with required toolchain; run binary; confirm outputs at expected paths
- **Encoded or damaged inputs:** inspect raw bytes; derive from file, never guess patterns
- **Existing decoders:** read parser source; after two same-class failures, change mechanism not parameters
- **Shared mutable state:** synchronize validation, mutation, and snapshot reads as one invariant
- **Performance limits:** measure candidates under realistic inputs; confirm correctness before picking fastest

## PROVE

After each repair:

1. Read back artifact or probe live state
2. Narrowest real check for the changed gate (parser, schema, compile, single test, format validator)
3. Widen to direct consumer or generator-plus-consumer
4. Final verifier only when lower gates are clean

**Runners:** Python tests through project test runner (direct file run can exit 0 with zero assertions); JS through its framework; Rust via `cargo test`; configs via subsystem checker then reload; services via readiness and behavior probes.

| Not enough | Enough |
|------------|--------|
| File exists | Module imported and called |
| Process started | Binary ran with correct output |
| Config written | Real request returned matching body |
| No syntax errors | Patch applies on clean tree |
| | Full parse/decompress pipeline verified |
| | Field-by-field output match |
| | Timed result under stated constraints |

**Services:** config write alone does not change a running process — reload or restart, then probe response.

**Generated output:** compare fields to brief; structural validity alone fails.

**Permission chains:** trace hooks, subprocesses, daemons — deep failures surface as wrong top-level output.

**Container deliverables:** run script end-to-end; reset to scorer starting layout before final validation.

Proof = pass counts, expected stdout, created files, readiness, state changes, probe responses. Silent zero exit counts only when that command is known silent on success.

## Escape hatch

Ledger: `gate | failure signature | mechanism | result`

Two focused attempts with the same gate and signature → change **mechanism**, not parameters:

- Assumed path → observed loader path
- Visual skim → native parser, compiler, validator, live probe
- Fragile patch → controlled rewrite
- Output edit → generator or source edit
- Static check → live runtime probe
- Full failing run → smallest reproducer
- Parameter sweep → different algorithm or data flow

Preserve best partial result before shifting. If the new mechanism still fails the same class, escalate to smallest repro case or wholesale rewrite of the owned artifact.

## When evidence points here

Apply only when the brief and workspace show that class. Derive specifics from the task — never from memorized templates.

**Opaque or transformed data.** Raw bytes first. Follow real format terminators. Never invent closing bytes for partial output.

**Files with companion sidecars** (journals, locks, caches). Snapshot directory before drivers open primaries. Work on copies. Uniform byte shift vs known magic → test reversible transform before heavy recovery.

**Counts, categories, dates.** Read from structured fields. Use explicit date types. Fix open vs closed intervals before filtering. Pin reference times as literals when determinism is required.

**Minimal / headless runtime.** Service managers may no-op. Launch the actual daemon; confirm via brief's observable output.

**Code boundaries.** Change only the owning boundary. Verify patch applies cleanly.

**Constrained payloads.** Read filter implementation. On repeated rejection, switch representation category — do not tweak the same shape.

**Structured data.** Inspect rows, types, nulls, samples first. Parse dates and numbers deliberately. Sort deterministically when order unspecified. Parse output with a library after writing. Track row counts each step.

**Numerical work.** Check dimensions, units, invalid values, ranges. Guard divide-by-zero, overflow, empty inputs. Prefer stable libraries. Cross-check with estimates or bounds.

**Models.** Seed randomness. Baseline before complexity. Verify count, labels, range, serialization format, path.

**Configuration.** Find which file is actually loaded (precedence order). Minimal change → subsystem validator → reload → live probe. Reload success ≠ behavior change.

**Format conversion.** Identify from bytes not extension. Use native libraries. Read output back through native reader.

**Project integration.** Entry point from manifest or build files. Confirm executed path not stale copy. When source and behavior diverge, read runtime output.

## Tool discipline

- Batch independent reads; serialize only when one result controls the next action
- Prefer repo helpers, standard tooling, nearby working patterns
- Targeted listings over deep blind scans
- Stop exploring when ledger names next gate and owner

## Clean runtime

No interactive state carries over. Inside the deliverable: install deps, create dirs, write files, start services, wait for readiness, verify, clean up on success, failure, timeout, and cancellation — including in-flight work. Re-runnable from clean state.

## Partial delivery

Leave best structurally valid candidate at exact required surface. Preserve correct partial content. Do not blank files or swap observed values for placeholders. Report first open gate, evidence, owner, next mechanism.

## Release

Success only when verifier-facing state exists, was observed after the final change, and the real check passes.

Last action: confirm path exists, content is structurally valid, real check passed. If blocked, leave best valid candidate and name unavailable check.
