# Tim Notebook — Issues & Implementation Guide

Derived from a full review of `PLAN.md` and `README.md` (the repository currently
contains no application code; these issues are all in the planning documents that
define the implementation). Ordered by priority — fix the top items first.

Each entry has:

- **Files** — where the problem lives
- **Problem** — what is wrong
- **Why it matters** — the concrete consequence if left unfixed
- **Implementation guide** — exactly how to fix it

---

## 1. Configuration constants contradict the plan's headline numbers

**Files:** `PLAN.md` §9.1 (per-request example), §8.1 (retrieval), §8.5/§9.1
(`num_predict`), Appendix C (recommended config), Appendix B (`bakeoff.py`)

**Problem:** The numbers that an implementation will copy first do not agree with
each other:

| Constant | Plan text | Appendix C / example |
|---|---|---|
| `num_ctx` | 3072 (§2.2, §9.2, §9.5, `OLLAMA_CONTEXT_LENGTH`) | §9.1 example and `bakeoff.py` default **4096**; quick tier **2048** |
| FTS/vector retrieval depth | "top 40" (§8.1) | `fts_k`/`vec_k` = **30** |
| Chunks per source | "max 3 chunks per source" (§8.1) | `max_per_source` = **2** |
| `num_predict` | **350** (§8.5, §9.1) | **200 / 250 / 700** per tier |

**Why it matters:** These constants drive the plan's central promises. `num_ctx=4096`
doubles the KV-cache allocation the §9.2 memory math assumes, pushing the "Snappy"
tier over its RAM budget on a 12 GB machine. The retrieval-depth mismatch means the
implemented behavior will not match the plan's description of retrieval. This is
the single highest-value fix: every other numeric claim in the plan (latency,
memory, hit rates) is downstream of these values.

**Implementation guide:**

1. **Decide the canonical values once** and write them in one place. Recommended:
   `num_ctx: 3072` for snappy/quality, `2048` for quick (smaller models need less);
   `fts_k/vec_k: 40`, `rrf_k: 60`, `top_n: 3`, `max_per_source: 3`; `num_predict:
   300` for chat tiers (comfortably above the 120-word/110-token answer while
   capping latency), 700 only for quality-tier artifacts.
2. **Make Appendix C the single source of truth** and add a sentence above the
   block: "These values are authoritative; if a section disagrees, the section is
   wrong — fix the section, not the config."
3. **Fix the two examples:** §9.1's JSON example must show `num_ctx: 3072`;
   `bakeoff.py`'s `def chat(model, prompt, num_ctx=3092)` → `3072`.
4. **Fix §8.1 step 4** ("max 3 chunks per source") to match Appendix C or vice
   versa — they must be identical.
5. **Add a golden-config test** to the test suite (see issue 11): a pytest that
   loads Appendix C verbatim and asserts the invariants (e.g. `num_ctx ≤ 3072`,
   `top_n * max_per_source` covers the documented assemble count). This test will
   catch the next drift automatically.

---

## 2. No backup design despite "Backup = copy `data/`"

**Files:** `PLAN.md` §5 ("Backup = copy `data/`. Restore = copy back."), §14 M5
("packaging, backups")

**Problem:** The architecture advertises one-command backup, but SQLite runs in
WAL mode (`PRAGMA journal_mode = WAL` per §6). Copying `notebook.db` while the
WAL is active silently loses every commit still in the `-wal` file; copying the
`-wal`/`-shm` files alongside is unsafe without a checkpoint (readers can be
mid-transaction). No backup procedure, schedule, or restore test exists anywhere
in the plan, even though M5 lists "backups" as a deliverable.

**Why it matters:** The product's core promise is "your notes survive the app
disappearing tomorrow" (§5, §11). The worst failure mode — a user's library
silently losing its most recent ingestion because the backup was a naive file
copy — has no spec and no test.

**Implementation guide:**

1. **Specify the backup procedure** in §5 (or a new §5.1):
   - Quiesce: stop the job queue, run `PRAGMA wal_checkpoint(TRUNCATE)` on an open
     connection, then copy `notebook.db` (the checkpoint makes the single file
     complete).
   - Or, simpler and crash-safe: `VACUUM INTO 'backup/library-<timestamp>.db'`
     on a live connection — produces a self-contained, checkpointed snapshot in
     one statement. Recommended.
2. **Back up the whole `data/` tree**, not just the DB: extracted Markdown,
   originals, and `gateway.json` live there too.
3. **Add the mechanics to M5 scope**: a `--backup` flag or an endpoint that
   performs the snapshot, plus retention (keep N latest) and a startup warning
   when no backup has been made in >7 days.
4. **Add a restore test** to the eval harness (§15): create a library, run
   ingestion, take a backup, ingest more, restore from the backup, assert the
   library matches the pre-backup state exactly. This is the test that proves the
   backup actually works.
5. **Exclude backups from sync** — store them under `%LOCALAPPDATA%\TimNotebook\backups`,
   never in OneDrive (§9.5 step 4 logic applies here too).

---

## 3. Scope contradiction: studio artifacts are "later" in one place and v1 in another

**Files:** `PLAN.md` §1 (TL;DR), §3 (v1/v2/v3), §14 (milestones), `README.md`
(feature table, roadmap)

**Problem:** §1 TL;DR defines v1 as "sources, grounded chat with verified
citations, per-source summaries, notes, search, job queue" and puts "**Later:
studio artifacts**, optional cloud backend, audio, OCR." But §3 lists studio
artifacts (FAQ, study guide, briefing, timeline, mind map) under **v2**, while
§14 puts studio in **M3** and §14 itself calls M0–M3 "v1". The README feature
table lists Studio as a core feature and the roadmap includes it in M3, without
flagging the phase.

**Why it matters:** Scope is the plan's core output. Anyone sequencing work from
the TL;DR will build one thing; anyone sequencing from the milestones will build
another. This will mis-sequence development and mislead readers of the README
about what v1 actually ships.

**Implementation guide:**

1. **Make a decision** (the open-decisions section, §17, is the right place to
   record it): either studio is v1 (then §1 TL;DR and §3 v1 list must include it)
   or studio is v2 (then M3's scope must drop it and M3 shrinks).
2. **If studio stays v1:** update §1 TL;DR ("Later:" line removes studio), §3's
   v1 list adds a studio bullet, and the README feature table annotates Studio
   with "M3 (v1)".
3. **If studio moves to v2:** update §14 M3 scope, move the studio artifacts row
   to a new M4+ or v2 milestone, and update the README roadmap table and the
   feature table's phase note.
4. **Cross-check every phase statement** afterward: §1, §3, README feature table,
   README roadmap, §14 milestone table, Appendix E (definition of done) must all
   agree on what v1 contains.

---

## 4. The evaluation metric cannot be measured against the shipped retrieval config

**Files:** `PLAN.md` §15 (Evaluation), §8.1 (retrieval steps), Appendix C
(`retrieve` config)

**Problem:** §15 sets "Retrieval **hit@6** … Target >85%" — "is the gold chunk in
the context?" But the retrieval config assembles only **3 chunks** locally
(`top_n: 3`, `max_per_source: 2`; §8.1 step 6 "Assemble: 3 chunks"). A 3-chunk
context can never satisfy a hit@6 criterion. The metric as written is
uncomputable against the shipped configuration.

**Why it matters:** §15 opens with "don't skip this" — the eval is the guard
against regressions when models, prompts, or chunk sizes change. An
uncomputable metric gets quietly skipped or gamed, and the plan loses its only
quality instrument precisely when a small model is most likely to regress.

**Implementation guide:**

1. **Redefine the metric at the right stage.** Two options:
   - **Retrieval-stage metric (recommended):** measure "gold chunk in the fused
     top-K list before the cap" — i.e. is the gold chunk in the 20-chunk fused
     candidate set (§8.1 step 3)? This isolates retrieval quality from the
     latency-driven chunk cap and is stable across tier changes.
   - **Assembly-stage metric:** measure hit@N where N is the assembled chunk
     count for that backend profile (3 local, 6 cloud). Targets then differ per
     profile and must be stated that way.
2. **Document whichever you pick** in §15 with the exact definition, so the
   harness and the target are unambiguous.
3. **Add the golden set to the plan as a concrete artifact:** where the
   questions/gold-chunks live (e.g. `tests/golden/<notebook>.csv`), how they are
   authored, and how they are versioned alongside the repo.
4. **Implement the eval to compute the metric at the documented stage** and
   report it in the CSV (§15's existing CSV + pytest harness).

---

## 5. The inference gate — the highest-risk component — has no test plan

**Files:** `PLAN.md` §5 ("the most important 20 lines in the app"), §9.3
(scheduling rules)

**Problem:** The single-inference gate (asyncio semaphore + priority queue,
§5/§9.3) governs preemption at chunk boundaries, per-job model pinning,
background-job pausing on battery, and the memory guard that refuses to load a
model below the free-RAM threshold. None of these have any test plan anywhere
in the document — contrast §10.8.9 (gateway), §11.11 (Obsidian), §15 (eval),
which all have explicit test lists.

**Why it matters:** A broken gate means the exact failure the architecture
exists to prevent: background embeddings starve interactive chat, two chat models
load concurrently and thrash the 12 GB RAM budget, or the memory guard fails
silently and the 8B tier pages the SSD mid-answer (4 tok/s → 0.4 tok/s). This is
the component most worth testing and the one currently untested.

**Implementation guide:**

1. **Build a fake inference backend** (the plan already assumes a fake Ollama
   transport for eval logic tests, §15 — extend it): a backend that yields
   control at chunk boundaries, reports a configurable resident size via
   `/api/ps`, and can be told to "load a model."
2. **Test matrix for the gate:**
   - **Priority:** a queued chat request preempts a running background job at the
     next chunk boundary — assert the job is cancelled/paused and the chat
     completes first, and that the job resumes afterward.
   - **Serialization:** two chat requests never run concurrently — assert the
     second waits for the first.
   - **Cancellation:** the `Stop` button aborts the HTTP request and frees the
     CPU (§12 requirement) — assert no model is left "busy" and no partial
     generation continues.
   - **Model pinning:** a job declaring `tier: quality` keeps the 8B loaded for
     its whole run — assert no mid-job reload.
   - **Memory guard:** when free RAM would drop below `memory_guard_gb` (1.0),
     the guard refuses to load (or unloads the idle model first with
     `keep_alive: 0`) — assert refusal and that the error is surfaced, not
     swallowed.
   - **Battery pause:** with `psutil.sensors_battery().power_plugged == False`,
     background jobs pause — assert they resume on power.
3. **Use a fake `psutil` too**, so tests run on any OS, not just Windows.
4. **Wire these into the §15 pytest harness** so they re-run with every model or
   prompt change.

---

## 6. The egress audit trail is deleted by the schema that creates it

**Files:** `PLAN.md` §6 (schema), §10.10 (trust features)

**Problem:** The `egress_log` table declares
`message_id INTEGER REFERENCES messages(id) ON DELETE CASCADE`. Deleting a chat
message (or a whole notebook, via `notebooks` CASCADE) destroys its egress audit
row.

**Why it matters:** §10.10 calls the egress audit log "what makes an opt-in
cloud feature defensible." If the evidence of exactly what was sent to which
provider can be deleted by deleting the message, the audit trail is not durable
evidence. For a privacy-first tool, that undercuts the feature's core claim.

**Implementation guide:**

1. **Change the FK** in §6's schema to `ON DELETE SET NULL` (keep the audit row,
   lose only the link) or no action with the app refusing to delete messages
   that have egress rows (better: messages with egress history should probably
   require explicit confirmation before deletion anyway).
2. **Add a `notebook_id` column** to `egress_log` (it currently only has
   `message_id`, which is nullable and only set for chat) so audit rows for
   artifact/digest egress survive message deletion and are filterable — §10.10
   says ingestion, digests, and artifacts honour the same policy, so they should
   be auditable too.
3. **Document the retention rule:** audit rows are never auto-deleted (they are
   the compliance record); the UI offers an explicit "delete history" action
   that clearly states audit rows are retained.
4. **Add a test:** delete a message that has egress rows → assert the rows still
   exist with `message_id IS NULL`.

---

## 7. The dependency list is incomplete — the first gateway connect would crash

**Files:** `README.md` (Quick start), `PLAN.md` Appendix A (setup), §10.8.3
(Job Object), §10.8.4/§10.9 (Credential Manager), §11.3 (YAML frontmatter)

**Problem:** Both setup instructions say:

```
pip install fastapi uvicorn pymupdf4llm markitdown trafilatura sqlite-vec psutil httpx
```

But: §10.8.3 explicitly requires **pywin32** for the Job Object
(`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`); §10.8.4/§10.9 require Credential Manager
access (also win32); §11.3 requires YAML frontmatter that "Obsidian and Dataview
actually parse" (needs `pyyaml` or an equivalent). None are listed. Also,
`psutil.sensors_battery()` (§9.3) is Windows-only and deserves a note.

**Why it matters:** Anyone following the quick start hits an ImportError at the
first "Connect OmniRoute" click — the feature the plan spends all of §10 on —
and will assume the feature is broken. This is the most likely first-run
frustration in the entire setup flow.

**Implementation guide:**

1. **Update both install lines** (README Quick start and Appendix A) to:

   ```
   pip install fastapi uvicorn pymupdf4llm markitdown trafilatura sqlite-vec psutil httpx pywin32 pyyaml
   ```

2. **Better: move to a `pyproject.toml`** (Appendix D already anticipates one)
   with a `[project] dependencies` list plus platform-conditional extras
   (`pywin32; platform_system == "Windows"`), and have Appendix A / README say
   `pip install -e .` — one list, one place to maintain.
3. **Add platform guards in code**: the gateway supervisor, Job Object, and
   Credential Manager paths are Windows-only; fail early with "this feature
   requires Windows" on other platforms rather than at import time.
4. **Note in §9.3** that `psutil.sensors_battery()` is Windows-only; on other
   platforms treat the machine as plugged in (or use an equivalent).

---

## 8. The gateway supervisor pseudocode contradicts its own process rule

**Files:** `PLAN.md` §10.8.3 (process management), §10.8.7 (code shape)

**Problem:** §10.8.3 says "**Launch `node <entry>`, not the `.cmd` shim**" because
the shim "mangles signals and exit codes." But §10.8.7's `connect()` sketch does
`subprocess.Popen(exe, cwd=..., ...)` where `exe` is the resolved JS entry — there
is no `node` in the command. As sketched, the process would be launched by
Windows association (or fail), which is precisely the failure §10.8.3 warns
against.

**Why it matters:** This is the sharp-edged M4 code (the plan calls the process
supervisor "where the sharp edges are"). Implemented literally from the sketch,
the first connect would fail or produce a process we can't signal/kill cleanly —
breaking the Job Object and adopt-on-crash guarantees that depend on holding a
real process handle.

**Implementation guide:**

1. **Rewrite the sketch** to resolve and pass `node` explicitly:

   ```python
   node = self._resolve_node()          # shutil.which("node") → validate >= 20
   entry = self._resolve_entry()        # npm root -g → omniroute JS entry
   self._proc = subprocess.Popen(
       [node, entry, "serve"], cwd=str(self.state_dir),
       stdin=subprocess.DEVNULL,
       stdout=self._log_fh, stderr=subprocess.STDOUT,
       env=self._env(),
       creationflags=CREATE_NO_WINDOW | CREATE_NEW_PROCESS_GROUP,
   )
   ```

2. **Add a `_resolve_node()` helper** to the pseudocode: check `node --version`
   ≥ 20 before spawning (§10.8.5 already requires this) and fail with the
   upgrade link if absent.
3. **Update the §10.8.3 bullet** to state the exact command shape so the code
   and the prose can't drift apart again.
4. **Add a test** (extend §10.8.9): with a fake entry, assert the spawned
   command's argv[0] is the `node` executable, not the `.cmd` shim or the `.js`
   file.

---

## 9. "Pin `omniroute@3.8.x`" is not a pin

**Files:** `PLAN.md` §10.8.5 (install on demand), Appendix C
(`"pinned_version": "3.8.x"`), §16 (supply-chain risk row)

**Problem:** §10.8.5 says "Pin the major/minor and never auto-update," but
Appendix C's `pinned_version` is `"3.8.x"` — a wildcard that permits any patch
release. §16 itself flags "auto-install pulls a broken or malicious npm release"
as a risk, yet the pin allows exactly that (any `3.8.*` patch, including a
compromised one).

**Why it matters:** OmniRoute "is the component that holds provider credentials
and mints API keys" (§10.8.5). A range pin means a compromised or broken patch
release is installed automatically on the next install/update check, with
credentials in scope.

**Implementation guide:**

1. **Replace `"3.8.x"` with an exact version** (e.g. `"3.8.53"` — the version
   §13's own SSE example uses) in Appendix C, and in every
   `npm i -g omniroute@<pinned>` command in §10.8.1, §10.8.5, and Appendix A.
2. **Keep the explicit "Check for gateway update" action**, but show the
   version diff and require a click — never auto-install (already specified;
   make the wording consistent with the exact pin).
3. **Add a test/UI assertion:** the connect flow's install command contains an
   exact version string, not a range.

---

## 10. Defender-exclusion instructions drift between sections

**Files:** `PLAN.md` §9.5 step 3, Appendix A step 3, `README.md` Quick start

**Problem:** §9.5 step 3 says exclude **two** folders — `%USERPROFILE%\.ollama\models`
**and** the app's `data\` directory — and gives the PowerShell for both.
Appendix A step 3 (the copy-paste setup script) excludes only the models folder.
The README's Quick start omits exclusions entirely.

**Why it matters:** §16 calls the Defender exclusion "the single cheapest
performance win on Windows" (2–3× ingestion speed, quicker cold loads). The
setup script people actually copy drops half of it, costing real perceived
performance with no explanation.

**Implementation guide:**

1. **Make Appendix A step 3 match §9.5 step 3 exactly** — add the second
   `Add-MpPreference -ExclusionPath "$env:LOCALAPPDATA\TimNotebook\data"` line.
2. **Add a one-line pointer in the README Quick start** ("see PLAN.md §9.5 step 3
   for the two Defender folder exclusions — run as Administrator") so readers
   don't have to dig.
3. **Optionally, have `run.bat`** (§9.5 step 6) detect whether the exclusions are
   set and print a reminder if not — a cheap DX guard against the drift recurring.

---

## 11. Missing test plans for behaviors that are already acceptance criteria

**Files:** `PLAN.md` §14 (M2 "kill the app mid-ingest and it resumes"), §10.5
(stream death), §8.3 (citations), §7.2 (chunking)

**Problem:** Several behaviors are stated as done-when criteria or rules, with no
test plan anywhere:

- **Job resumability/idempotency** — M2's "kill the app mid-ingest and it
  resumes": no test for restart-resume, stage commit/rollback, or avoiding
  re-embedding already-embedded chunks.
- **Mid-stream death** — §10.5: keep partial text, mark `complete: 0`, offer
  retry: no test.
- **Citation parsing/verification** — §8.3: parser `\[S(\d+)\]` and overlap
  scoring: no edge-case tests (`[S0]`, duplicate markers, markers pointing at
  chunks outside the notebook, empty citations).
- **Chunking rules** — §7.2: never split mid-sentence, split tables with
  repeated headers, skip boilerplate, merge <120-token runs: no tests.

**Why it matters:** These are the behaviors most likely to break silently —
small models emit malformed citations, Windows sleep interrupts ingestion, and
stream failures are exactly when correctness matters most. Untested, they will
each surface as a confusing bug in the field.

**Implementation guide:**

1. **Resumability test:** run a synthetic ingest job, kill the process mid-job
   (or raise a simulated crash at each stage boundary), restart, assert the job
   continues from the last committed stage and the final library is identical to
   an uninterrupted run (idempotent).
2. **Stream-death test:** fake backend that emits 50 tokens then raises; assert
   the message is saved with `complete: 0`, partial text preserved, and the retry
   path works.
3. **Citation parser tests:** table of hostile inputs (`[S0]`, `[S12]`,
   `[S1][S1]`, `[S9]` with only 2 chunks, text containing literal
   `[S1]` in a quote, no markers) → expected parse/validation outcomes.
4. **Chunker tests:** long paragraph split (no mid-sentence break), table split
   with header repeat, boilerplate skip, short-run merge, encoding/line-ending
   normalization (§7.1).
5. **Golden-config test** (from issue 1): assert Appendix C's constants against
   the documented invariants — this catches doc/config drift automatically.

---

## 12. Citation verification thresholds are undefined, so the ">90% validity" target is unmeasurable

**Files:** `PLAN.md` §8.3 (citation protocol and verification), §15 (targets)

**Problem:** §8.3 says to "Flag sentences with no citation or **near-zero**
overlap" — no threshold, no similarity method (token-overlap formula? optional
embedding similarity?), no calibration. §15 then sets "Citation validity …
Target >90%." "Near-zero" will be implemented differently by whoever writes it,
and the >90% target cannot be calibrated or verified without a defined method.

**Why it matters:** Verified citations are the product's core differentiator —
"the honest alternative to pretending a 3B model is always right." An undefined
scorer produces a flag that fires on everything (annoying) or nothing (a lie),
and the target becomes decorative.

**Implementation guide:**

1. **Define the scorer concretely in §8.3:** e.g. Jaccard token overlap between
   the answer sentence and the cited chunk text, with the sentence marked
   `verified` at overlap ≥ 0.15 (tunable), `unverified` below; plus the existing
   structural checks (marker exists in context, chunk belongs to the notebook).
   State the formula and the default threshold in the doc.
2. **Specify calibration:** build the §15 golden set with human-labeled supported
   / unsupported sentences; run the scorer; adjust the threshold so the scorer
   matches human labels on the golden set, then freeze it as the default.
3. **Define citation validity for the §15 target** using the same scorer (e.g.
   "% of cited sentences with overlap ≥ threshold"), so the metric and the
   implementation share one definition.
4. **Add scorer tests** (issue 11, citation parser) including boundary cases at
   exactly the threshold.

---

## 13. Broken anchor link in the README

**Files:** `README.md` ("→ Full reasoning" line under the hardware table)

**Problem:** The README links to
`PLAN.md#21-hardware-profile-windows-11--12-gb--512-gb-ssd--4-core-10th-gen`, but
the actual heading is "### 2.1 Hardware profile: Windows 11 · 12 GB · 512 GB SSD ·
4-core 10th-gen **Intel**". GitHub anchors include the final word, so the correct
anchor ends in `-intel`.

**Why it matters:** A one-character-class fix; the link currently 404s to the
exact section the README points readers to for the hardware rationale.

**Implementation guide:**

1. Change the link to:
   `PLAN.md#21-hardware-profile-windows-11--12-gb--512-gb-ssd--4-core-10th-gen-intel`
2. **Audit every other README→PLAN anchor** the same way (the rest of the
   README's anchors — §9.4, §10.1, §11.5, §5–8, §14, §17, Appendix F, etc. —
   were checked and are correct; only this one is broken).

---

## 14. "No Node at runtime" is contradicted by the headline optional-cloud feature

**Files:** `README.md` (architecture line), `PLAN.md` §10.8

**Problem:** The README's architecture summary says "No Docker. No Postgres.
**No Node at runtime.** One Python process, one SQLite file, one browser tab."
But the optional cloud feature — a headline README feature — installs and runs a
Node process (the OmniRoute gateway, "the app installs and starts the gateway
itself").

**Why it matters:** Minor, but the README's most quotable architecture claim is
inaccurate for a featured mode; a reader deciding between local and cloud mode
will be confused when the first cloud connect spawns Node.

**Implementation guide:**

1. Reword to: "No Docker. No Postgres. **No Node required for local mode** (the
   optional free-cloud gateway runs on Node and starts on demand)."
2. Keep the rest of the sentence intact — the one-process/one-DB claim is
   still true for the default mode.

---

## 15. Headline latency/weight numbers drift across sections

**Files:** `PLAN.md` §1 (TL;DR), §2.2, §9.2, §9.4, `README.md` (hardware table)

**Problem:** Quick-tier full-answer time is given as "~25 s" (§1 TL;DR),
"~25–30 s" (§2.2), "~28 s" (§9.4), and "~27 s" (README). 4B model weights are
"~2.6 GB" (§2.1, §2.2) but "2.4 GB" (§9.2). The 4B full answer is "~50 s" in
TL;DR/§2.2/README but "~52 s" in §9.4.

**Why it matters:** These are the plan's headline numbers and the basis of the
tier-selection UX ("Quick ≈ 25 s · 4B ≈ 50 s on this machine," §12) and the
memory budget (§9.2). The day-one checklist (Appendix F) exists precisely to
replace estimates with measurements — but the estimates should at least be
internally consistent so measurement can confirm or refute a single set of
numbers.

**Implementation guide:**

1. **Pick one canonical number per quantity** (e.g. quick ≈ 28 s, 4B ≈ 50 s,
   4B weights ≈ 2.6 GB), and mark all of them "estimate — replace with your
   bake-off numbers (Appendix F)."
2. **Fix the outliers:** §9.2's 4B weight figure → 2.6 GB; align §9.4's "~52 s"
   with the ~50 s used elsewhere (or round consistently).
3. **Add a pointer in §9.4:** "these are the plan's estimates; Appendix F step 12
   (time one real answer) replaces them — update this table when you do."
4. Re-check the README table against §9.4 after the change so the two match.

---

## 16. No LICENSE and no .gitignore, despite both being referenced

**Files:** `README.md` (licensing notes), `PLAN.md` Appendix D (repo layout),
repository root

**Problem:** The README says the app "is intended to be permissively licensed,"
and Appendix D's layout marks `data/` as "gitignored." Neither `LICENSE` nor
`.gitignore` exists in the repository — only `PLAN.md` and `README.md` are
tracked.

**Why it matters:** The licensing section already flags AGPL/commercial-license
checks (PyMuPDF) and model-weight terms. Shipping without a license file adds
friction at every future distribution step, and once the app exists, an
unignored `data/` directory is a data-leak waiting to happen (the README's own
privacy position makes an accidental commit of the library or database
embarrassing at minimum).

**Implementation guide:**

1. **Add a `LICENSE` file** — MIT is the natural choice given the plan's
   "permissively licensed" intent and the MIT-family components (OmniRoute).
   Keep the README's third-party caveats (model weights, PyMuPDF AGPL) as a
   separate "third-party licensing" section.
2. **Add a `.gitignore`** at the repo root, at minimum:

   ```
   # app data and state (never commit user libraries or databases)
   data/
   *.db
   *.db-wal
   *.db-shm
   %LOCALAPPDATA% paths are outside the repo, but keep the repo clean anyway

   # Python
   __pycache__/
   *.py[cod]
   .venv/
   venv/
   .pytest_cache/
   *.egg-info/

   # gateway / logs / backups
   logs/
   backups/
   ```

3. **Verify** with `git check-ignore data/notebook.db` that the pattern works
   for the actual data paths.

---

## 17. Schema details that will bite later

**Files:** `PLAN.md` §6 (schema), §7.5 (dedupe)

**Problem:**

1. `sources.sha256` has **no UNIQUE constraint** — §7.5 dedupe ("Dedupe by
   `sha256` and tell the user which existing source matches") relies entirely on
   application logic. Concurrent uploads of the same file can create duplicate
   sources.
2. FTS5 external-content triggers are specified for `chunks`, but **no vector
   sync path** is specified for `chunk_vec` when a chunk is updated or deleted.
   The FTS index and the vector index would drift apart (§6 even says "never
   silently mixing spaces" for embeddings — the same principle applies to
   updates).

**Why it matters:** Both are cheap to fix now (one constraint, one trigger set)
and expensive to untangle later: duplicate sources double-count ingestion and
search results, and a drifting vector index quietly degrades retrieval with no
error — the failure mode §6 explicitly warns against.

**Implementation guide:**

1. **Add `UNIQUE (notebook_id, sha256)`** to `sources` (scoped per notebook so
   the same file can legitimately exist in two notebooks) — or `UNIQUE (sha256)`
   if a file should be indivisible across notebooks; pick one and document it.
   On conflict, return the existing source with a "already added" message
   (§7.5 behavior).
2. **Add vector triggers** alongside the FTS triggers: `AFTER UPDATE/DELETE ON
   chunks` → `UPDATE/DELETE chunk_vec` (rowid = `chunks.id`), mirroring the
   existing FTS trigger pattern.
3. **Add a consistency test:** ingest a source, update a chunk, assert both
   indexes reflect the new text (FTS query finds it; KNN returns the updated
   vector).
4. **Note both in §6** so the schema doc matches the implementation.

---

## 18. No plain Markdown export endpoint, though it's a v1 feature and a fallback

**Files:** `PLAN.md` §3 (v1 scope), §11.9 (fallback behavior), §13 (API surface)

**Problem:** §3's v1 list includes "export notebook to Markdown." §11.9 specifies
the fallback: Obsidian not installed → "Export as Markdown (the same renderer,
to a folder)." But §13's API surface has only the two Obsidian export endpoints
(`POST /api/notes/{id}/export/obsidian`,
`POST /api/notebooks/{id}/export/obsidian`) — there is no plain Markdown export
endpoint, and no export-to-folder path at all.

**Why it matters:** This will be discovered during M3 (the milestone that builds
export), forcing an unplanned endpoint and UI work — or worse, the fallback
ships without the endpoint it references.

**Implementation guide:**

1. **Add the endpoint to §13's table:**
   `POST /api/notebooks/{id}/export/markdown` (SSE, job-backed like the bulk
   Obsidian export) writing rendered `.md` files to a user-chosen folder —
   reusing the Obsidian renderer (frontmatter + body), per §11.9's "the same
   renderer."
2. **Clarify the relationship:** the Obsidian export and the plain Markdown
   export share the renderer; Obsidian export adds vault discovery, atomic
   writes, `obsidian_exports` bookkeeping, and wikilinks.
3. **Add a test** to the §15 Obsidian round-trip suite: export to a plain
   folder, assert the same frontmatter/wikilink rules apply (the renderer is
   shared, so one test covers both).

---

## 19. Env-var setup drift and a stale token limit

**Files:** `PLAN.md` §9.1 (server env table), §9.5 step 1 (setup list), §7.2
(chunking)

**Problem:**

1. §9.1's server-level env table includes `OLLAMA_FLASH_ATTENTION` and
   `OLLAMA_KV_CACHE_TYPE`, but §9.5 step 1's "set these once" list omits both
   — the setup instructions don't install the knobs the performance section
   recommends.
2. §7.2 says to keep a safety margin "so chunks never silently truncate at
   **2,048** tokens," but every context setting elsewhere is 3072/4096
   (`OLLAMA_CONTEXT_LENGTH=3072`, per-request `num_ctx`). The 2,048 figure is
   stale.

**Why it matters:** §9.5 is the "do these once, in this order" checklist — as
written it omits two performance knobs, and the stale 2,048 limit will confuse
chunk-size tuning (chunks can never hit the real limit of 3072 anyway, so the
margin math is wrong).

**Implementation guide:**

1. **Add the two variables to §9.5 step 1's table** with the same "(measure /
   verify on your build)" caveats §9.1 gives them, so the setup list matches
   the recommendation table.
2. **Fix §7.2** to reference the real context limit: "…so chunks never silently
   truncate at the configured `num_ctx` (3072 on this machine)."
3. **Cross-check Appendix A's env-var block** against §9.5 step 1 — both should
   carry the same set (Appendix A currently mirrors §9.5, so fixing §9.5 fixes
   both).

---

## Priority summary

| # | Issue | Priority | Effort |
|---|---|---|---|
| 1 | Config constants contradict the plan | **High** | Low (doc edit + config test) |
| 2 | No backup design (WAL) | **High** | Medium |
| 3 | Studio scope contradiction (v1 vs later) | **High** | Low (decision + doc edits) |
| 4 | Eval metric unmeasurable (hit@6 vs 3 chunks) | **High** | Low |
| 5 | Inference gate: no test plan | **High** | Medium |
| 6 | Audit log deleted by schema cascade | **High** | Low |
| 7 | Missing dependencies (pywin32, pyyaml) | **High** | Low |
| 8 | Gateway supervisor pseudocode vs process rule | **High** | Low |
| 9 | `3.8.x` is not a pin | **High** | Low |
| 10 | Defender-exclusion drift | **Medium** | Low |
| 11 | Missing tests: resumability, stream death, citations, chunking | **Medium** | Medium |
| 12 | Citation thresholds undefined | **Medium** | Low–Medium |
| 13 | Broken README anchor | Low | Trivial |
| 14 | "No Node at runtime" wording | Low | Trivial |
| 15 | Latency/weight number drift | Low | Low |
| 16 | No LICENSE / .gitignore | Low | Trivial |
| 17 | Schema: sha256 uniqueness, vector triggers | **Medium** | Low |
| 18 | Missing Markdown export endpoint | **Medium** | Low–Medium |
| 19 | Env-var drift + stale 2,048 limit | Low | Trivial |

Items 1–4 are the ones that would most directly corrupt the implementation or
its measurement; they should be resolved before M1 starts.
