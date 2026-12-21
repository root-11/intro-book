# PART_II.md

STATUS 2026-12-21: largely EXECUTED. This document was written as a plan;
the book now carries it as chapters 45-57 (markers below). Retained as a
design record; moved from the repo root to `design/` so it is versioned.
Live remainder: Group B (schema evolution) - carried in PLAN.md.
Original subtitle line follows, unchanged:

A proposal for review. Amend in place. Outline only - no prose written yet.

## What this is

The Intro book (Parts 1-10 + Closure) is the **first act: building something that works** - a deterministic in-memory simulator that scales, parallelises, and persists. Part II is the **second act: living with it** once it is in service. The seed is already public: the §44 "horizon" names nine gaps where what *is* in the book leaves a real gap the moment the system has to ship, run unattended, be observed, recover, evolve, and be handed to someone else.

The first act's spine was **scale** (100 → 10K → 1M → streaming); each Part moved up one order of magnitude. Part II's spine is **time in service**: ship it → run it unattended → push it onto new hardware → keep it alive as the schema drifts and the team turns over. Each Part moves the same ecosystem simulator further along its life, and each step forces the next discipline.

## Relationship to the other two books

- **Intro (first act).** Part II back-links into it constantly; it is the prerequisite. Every Part II topic answers "the Intro built X; in production X is not enough because...".
- **Monograph (parked third book).** Owns distributed ECS, the API-Compiler, temporal patterns, log-as-database at request scale. Part II stays **single-node and in-memory**, like the Intro. Where a topic grazes monograph territory (crash-consistency vs log-as-database; schema-as-data vs the API-Compiler) Part II names the boundary and stops, pointing forward exactly as §44 points forward.

## Decisions (settled 2026-06-07)

<!-- EXECUTED: opener = chapter 45, finale = chapter 57, both wired into
     SUMMARY; economic frame carried in 45 and the operations chapters. -->

- **Home: this book.** Part II continues the Intro repo as appended Parts (not a separate book). The §44 close's "the second act ... is the next book" becomes "the next part" - but that edit lands only once Part II is wired into SUMMARY, so the live book never promises a part that is not there.
- **§45 "Living with it" is the act-two opener**, placed right after §44. Drafted at `book/trunk/45_living_with_it.md`. It carries the pitch (cost of ownership; software dies of cost, not bugs; leverage; the capex-up-front / opex-is-margin economics; the five questions as a forward map; a three-item self-audit).
- **§44 stays the act-one closer.** Its "**The horizon: living with it at production scale**" section is the **contract** for Part II - the enumerated promise the finale is checked against.
- **A new finale chapter ends the book after Part II.** Its two jobs: (1) confirm the §44 horizon headline was delivered (Bjorn's checkpoint - every gap named there is now a chapter), and (2) hold "**Where to go next**" relocated out of §44. Relocate only when the finale exists, so the current ending keeps its reading list in the meantime.
- **Economic frame is load-bearing.** Capex is paid once; opex is margin you do not keep; the not-free abstractions (managed queue, per-request DB, orchestration tier, metrics vendor) bill forever. Single-node/in-memory is, among other things, an operating-cost strategy. This is §41 dependency-pricing read off the balance sheet. Hammered in §45; recurs through the operations chapters.

## Open structural questions (settle before authoring)

1. ~~**Home.**~~ Resolved: this book (see Decisions).
2. **Granularity.** Nine gaps → how many chapters? Resolved for the SoA-limits arc: five chapters (A-E) built as chronological weekend projects, FP fragility folded in as the correctness capstone (D) and heterogeneous compute as the finale (E). Still open for the operations and evolution groups.
3. **Through-line code.** Does Part II keep extending `code/sim`, or does each topic get its own small specimen like `code/logger`? Operations topics (crash recovery, observability) want a running simulator; the limits topics (SoA-does-not-pay, FP geometry) want isolated specimens.
4. **Measurement reach.** The Intro's moat is measured-not-asserted on four machines. Several Part II topics measure cleanly (crash-recovery throughput, reduction-order divergence, GPU transfer break-even, SoA-does-not-pay crossover). Two resist it (the social layer; hard real-time WCET needs an RTOS, not the four boxes). Mark which carry numbers and which are honest prose.

## Proposed structure

Five groups, mapped to the cost-of-ownership criteria the §40 callout and §44 close already name. Working chapter count: 9-12.

### Group A - Operations: running it unattended  *(criterion: operations)*

<!-- EXECUTED: written as chapters 46-50 (46 the log survives power loss,
     47 observation is a read-only system, 48 reductions don't parallelize
     freely, 49 the worst case is the only case, 50 it runs without you). -->

The spine of Part II. The Intro's simulator runs on a developer's machine with a human watching; production removes the human.

- **Crash consistency.** "The log is the world" holds only while the log survives power loss. Torn writes, fsync barriers, atomic rename, idempotent replay after a half-written batch. *Builds on:* §37 (log), §38 (fsync named once). *From scratch then price:* hand-roll an atomic-append + replay; then read what a WAL/SQLite actually guarantees. *Measurement:* recovery correctness under injected torn writes; replay throughput. *Monograph boundary:* stops short of log-as-database.
- **Observability.** `print!` every column is a debugger's story, not an on-call engineer's at 2 AM. Metrics, tracing across queue boundaries, structured logs, alerting - all as **read-only systems** whose write-set is a metrics table the §35 boundary ships out beside the log. *Builds on:* §13 (system as function), §35 (boundary queue), §37 (log). *Measurement:* overhead of the metrics system per tick (it must be ~free or it changes what it measures).
- **Numerical determinism under parallelism.** Same seed, different thread count, different bits - the §16 callout, made a chapter. Fixed reduction order or integer/fixed-point accumulation. *Builds on:* §16 (determinism), §31-§34 (concurrency). *Measurement:* world-hash divergence as a function of core count; the cost of the fixed-order fold vs the racy one.
- **Hard real-time.** §39's anytime algorithms are soft real-time; when a missed deadline is a *fault*, you need WCET, bounded jitter, no allocation/syscall in the inner loop, `SCHED_DEADLINE`. *Builds on:* §4 (budget), §39 (anytime). *Measurement:* honest prose + jitter histograms; true WCET needs an RTOS, flag as beyond the four boxes.

### Group B - Evolution: changing it after ship  *(criterion: extendibility)*

<!-- LIVE 2026-12-21: no chapter yet. Carried in PLAN.md under "Live plan
     carried from PART_II.md". Open decision (Bjorn's): standalone chapter
     or folded into the chapter 46 log/replay material. -->

- **Schema evolution.** §36 versions a save with a header byte; renaming a column, splitting one, changing a unit, back-filling a derived column is a project, not a paragraph. The column-direct format makes every file in the wild a hostage to today's layout; the §37 triple-store is the start of the fix. Schema-as-data: a column registry + a forward/back migration runner. *Builds on:* §36 (serialization), §37 (triple-store). *Measurement:* migration throughput; size/space of triple-store vs column-direct under schema churn. *Monograph boundary:* schema-as-data is the doorway to the API-Compiler; name it, do not walk through.

### Group C - Reaching for more hardware  *(criterion: performance)*

<!-- satisfied via Group D chapter E, written as chapter 56
     (bandwidth_is_the_ceiling) with code/heterogeneous and code/gpu_probe. -->

- **Heterogeneous compute.** *Relocated to Group D as chapter E*, the finale of the weekend-project spine, where the EBP "false by irrelevance" reframe gives it its narrative setup (you climb to the GPU only when the active working set alone blows the one-core budget). The performance criterion is satisfied there; this group is kept as a pointer so the criteria map stays complete.

### Group D - Knowing the limits  *(criteria: memory, maintainability, correctness)*

<!-- EXECUTED: written as chapters 51-56 with the code crates exprtree,
     scenegraph, spreadsheet, fpfragility, heterogeneous, gpu_probe. The
     "Built + measured" annotations below are the pre-chapter working notes;
     the chapters themselves are the authoritative text. -->

The honest counterweights. The Intro sells SoA hard; intellectual honesty needs the cases where it is wrong.

- **Where SoA does not pay.** The honest counterweight to §3/§7: recursive/topology-dominated structures, very small N (pointer-chase constant factor wins), APIs that must hand structured rows to non-ECS consumers. SoA is a default, not a law. Answered with measurement, not assertion. Built **Rust-first** (that is where the measurements are honest; the Python port is deferred per the editions-diverge rule) as a chronological sequence of weekend-sized `code/` crates with a simple test API, each measuring a *crossover* rather than declaring a verdict. They build on each other in order and physically reuse each other's code (C is built from A and generalizes B), and each chapter ends on the side-effect the next one resolves - the book's running tease device (the one nerditation flagged as what kept him reading). The chain: **A** layout → **B** propagation → **C** incrementality → **D** correctness → **E** hardware.
  - **A. Expression evaluator** (recursive, pure). Three representations of one arithmetic AST: `Box<Node>` pointer tree; flat arena with child indices; linearized post-order, evaluated by a single forward pass over a `Vec` with a value stack. The third *is* a stack-machine / RPN bytecode VM - flattening a recursive structure for traversal is compilation to a linear instruction stream, which is the chapter's reframe (the limit is a design axis: how often do you rewrite topology vs walk it). Workloads: bulk eval (traversal-dominated, flat wins), structural mutation (topology-dominated, pointers win), deep targeted path / tiny N (constant factor, the small-N carve-out, measured). *Crossover:* the edit-to-traverse ratio. *Builds on:* §3, §7, §14. *Cliffhanger:* flat wins on traversal but loses on mutation - what if the structure changes every tick? (→ B)
    - *Built + measured (crate `code/exprtree`, dev box Ryzen 9 270; cross-machine pending).* Contract tests assert all three reps agree bit-for-bit before and after edits. Findings, with two corrections the measurement forced on the plan: **(1)** the win is the *access pattern*, not flat storage - the arena (contiguous `Vec` traversed in tree order) does **not** beat the pointer tree anywhere; only the *linearized* flat form, traversed sequentially, pulls ahead (1.25x at 131k nodes, 1.91x at 2M). The arena becomes the chapter's control that makes the point honest. **(2)** the pointer-wins carve-out is a *cache-resident band* (~127-1023 nodes, flat 0.83-0.93x), not "small N" - below ~100 nodes flat wins again on raw loop-vs-recursion overhead. So the prose claim is "scattered vs sequential traversal", and "tiny N" must be stated as the cache-resident middle, not the smallest. **(3)** edit-vs-traverse crossover at this N is ~1 edit per 4 evaluations (r* ≈ 0.19), and since both flat's eval advantage and its O(N) recompile scale with N, that ratio is roughly scale-invariant - a property of the workload mix, not the tree size.
  - **B. Scenegraph transforms** (recursive + dirty propagation). A node's world transform is its parent's world transform composed with its local one; reparenting mutates topology. Recompute only the dirty subtree, not the whole hierarchy. The warm-up for dirty propagation through a graph. *Crossover:* dirty-subtree fraction vs full repropagate. *Builds on:* A, §14. *Cliffhanger:* dirty propagation works on a tree, but real dependencies form a graph, not a hierarchy. (→ C)
    - *Built + measured (crate `code/scenegraph`, dev box Ryzen 9 270; cross-machine pending).* Flat pre-order layout (parent < child, subtree = contiguous range), 2D affine transforms, three propagation paths that agree bit-for-bit (contract test). Findings: **(1)** A's layout thesis reconfirmed on a tree - the flat sequential full sweep beats the scattered pointer-tree walk 2.3-2.8x at 100k-1M nodes. **(2)** the named crossover: incremental (recompute only dirty subtrees) wins overwhelmingly when little moved (910x at 0.1% dirty, 5.7x at 10%, 1.7x at 20%) but **loses above ~40-50% dirty** - past there the branchless full sweep beats track-and-skip (0.72x at 60%; even 100%-dirty incremental is 0.77x because the dirty-list indirection costs more than it saves once nothing is skipped). "Recompute only what changed" is a default with a ceiling. **(3)** a second axis the plan did not name: *locality of the dirty set*. At the same ~9% dirty count, one contiguous subtree is 13x faster than full while scattered leaves are ~as slow as full (10.8x apart from each other) - so incremental pays only when the dirty set is also local (§28 "recompute beats maintain" flavour, and the hook into C, where a DAG denies you contiguous dirty ranges). **(4)** arc note: the transform is a 6-field record touched as a unit, so AoS `Affine` is right and SoA-splitting it buys nothing - columns are a default, not a law, restated where they do not apply.
  - **C. Spreadsheet recalc** (formula trees in a dependency DAG) - *composes A, generalizes B*. Each cell's formula is an A-style expression tree; the cells form a dependency DAG; recalculation is a topological sort of that DAG, the §14 thesis made executable (a recalc engine is "the program is a topological sort of who-reads-what-who-wrote"). Teaches the practical answer to "rewrite vs walk": **do not recompute, invalidate.** Dirty markers; a demand-prioritized deferred-work queue (recompute the visible viewport first, defer off-screen; a query pulls cells to the front of the queue); **early cutoff** (recompute a dirty cell, and if its value is unchanged, stop - the change did not falsify its dependents, so the dirty wave dies there); **patch-recompute at scale.** Large case: a **pivot table too big for RAM** (a real memory-bound pain today) - recompute the dirty cone in patches under a memory ceiling, demand-first. *Crossover:* recompute-the-dirty-cone vs recompute-all, as a function of dirty fraction. *Builds on:* A, B, §14, §16, §35. *Cycles:* the DAG forbids them; detection is the circular-reference error, a clean §14/§16 beat. *Cliffhanger:* incremental recompute scales past RAM, but a pivot is a pile of additions and the sums are wrong. (→ D)
    - *Built + measured (crate `code/spreadsheet`, dev box Ryzen 9 270; cross-machine pending).* Per-cell formula = A-style `Expr` over `Cell` refs + `Sum`/`Max` aggregates (composes A); cells in a dependency DAG, id-order = topo-order (generalizes B); column-major storage so aggregates sweep sequentially. Full / cone / cone+cutoff strategies; contract tests prove cone and cutoff match a full recompute bit-for-bit. Findings: **(1)** *nature of the change, per Bjorn:* the dirty set is the cone of a realistic edit (single cell or fill-down), never a random scatter - so the crossover is swept by a fill-down of k cells. Incremental wins until the fill-down covers most of the sheet (16x at k=1, 2.8x at 31% dirty, 0.99x at 100%). **(2)** the non-obvious one: **"incremental" does not make an aggregate incremental** - a single-cell edit's cone is tiny in count but if it feeds a column `SUM` the recompute re-scans the whole column, so one edit still costs O(column). That is the 16x ceiling (≈ the column count) on the cone win, and the reason real engines delta-maintain or patch aggregates. **(3)** early cutoff is decisive at a high-fan-out hub: a sub-maximal edit absorbed by a `MAX` never reaches a 200k-cell dashboard - cutoff 54x over full and 37x over the no-cutoff cone (recomputed 16 cells vs 200,017). Dirty propagation alone recomputes the lot; cutoff (validation cheaper than recompute) is what saves it. **(4)** pivot patch: re-sum only the dirty columns (each a contiguous range), linear in dirty-column count (101x at 1 of 100 columns); the bigger-than-RAM case needs only the dirty columns resident. *Note:* the cone-crossover and cutoff measurements pre-mark the cone (a maintained dirty set), while cutoff times marking+recompute together since its pruning is inherently dynamic - the realistic cost of each.
    - *At scale (1e9 cells; `scale` binary in `code/spreadsheet`, dev box Ryzen 9 270 + NVMe).* Bjorn's point: 1M cells is small; a billion is the impressive number, and it *forces a representational change that is itself the lesson*. The per-cell `Box`-`Expr` cannot reach 1e9 (~160 GB of formula objects; cannot be allocated), so the **program goes SoA**: the formula graph collapses from a tree per cell to a *template per column* (250 templates = 2 KB for a billion cells), and the dependency graph from an explicit edge list to an *implicit rule*. "Columns are the default" applied to the program, not just the data. Measured: dataflow full recompute 224 ms / 35.7 GB/s vs a 1000-row fill-down patch 46 us (~5000x less work). The pivot is taken to disk and **bigger than RAM**: at a 36 GB file on a 30 GB box the full pivot is **15.99 s** of real disk reading while a 3-dirty-column patch is **99 ms** (432 MB read) - the same pivot was 929 ms when a 4 GB file fit in cache, so the in-RAM-to-disk inflection is measured, not asserted. Bytes-moved and working-set are exact at any size; only the time needs the file to exceed RAM. *Nature of the change at scale:* the dirty set is still the cone of a real edit; the disk patch reads only the dirty columns (each a contiguous range), so a sheet too big for RAM needs only those columns resident. **Memory pegging (Bjorn's framing):** the pivot streams each column through a fixed 16 MB tile, so the working set is a constant you choose - independent of the 144 MB column height or the 36 GB grid. OOM is made structurally impossible (the process never asks for more than a tile), not merely unlikely. Few programs peg memory deliberately; this is the smallest honest demonstration, and the deeper version - peg the recompute and the write-back too, then 2D-block when neither dimension fits - is flagged as the reader exercise. *Footnote (Bjorn's):* the point is to leave RAM - size the problem with the math, RAM < problem < disk (each GB of RAM is 250 M f32 cells). Scratch file goes to real disk, never tmpfs `/tmp`. *Ties to D:* the column sums accumulate in f64 (an f32 running total over millions of rows would lose its low bits).
  - **D. Floating-point fragility** (the correctness capstone). C made the spreadsheet incremental and bigger-than-RAM; now the answers are wrong. A pivot is a lot of additions, and floating-point addition is neither associative nor exact: summation order changes the total, catastrophic cancellation destroys it, and a different reduction order (the §16/§48 lesson, now biting a single cell) gives a different value. Layout cannot rescue you - a perfectly columnar sum is still wrong. Fixes: ordered / pairwise / Kahan summation, integer or fixed-point accumulation, interval bounds. The geometric face of the same fragility: robust predicates and degeneracies (a perfectly SoA Delaunay triangulation is still wrong on collinear points). This absorbs the old standalone "floating-point geometry" bullet. *Builds on:* §2 (floats), §16/§48 (reduction order). *Measurement:* error accumulated by a naive sum vs an ordered/Kahan sum on a real pivot column; a degenerate input that breaks a naive predicate. *Cliffhanger:* now it is correct and incremental, but the active working set is still bandwidth-bound on one core. (→ E)
    - *Built + measured (crate `code/fpfragility`, dev box Ryzen 9 270; cross-machine pending; error figures are IEEE-754, portable).* Three faces, contract tests for each. Findings: **(1)** *summation* on an ill-conditioned ledger column (small entries + one huge offsetting pair): naive loses the entire true sum (reports ~0 where the answer is -2284), reversing the input changes the result (non-associative), and a different tile size gives a different total - the direct payoff to C, whose pivot patch matched the full pivot only because it summed in the same order. Kahan is exact at ~1.6x naive cost. *Bonus:* pairwise is **2.2x faster** than naive (serial `+=` dependency chain vs vectorizable subsums) and accurate - the accurate method is the fast one, and it is the tree-reduction shape E uses. **(2)** *incremental drift:* a delta-maintained running sum never equals a fresh recompute; the absolute gap stays small (~3) but its relative size explodes (~1000x, to 8.7e-12) once cancellation shrinks the true total - aggregates must be re-anchored, not trusted (the honest answer to C's "delta-maintain the aggregate" temptation; the original "grows monotonically with edits" guess did NOT hold - the gap is persistent, not growing). **(3)** *geometric predicate:* naive `f64` orientation is wrong on **99.3%** of near-collinear triples (~2^30 coords) while exact i128 is correct at ~the same cost (1.34 vs 1.38 ns) - the geometric face, layout-orthogonal, absorbing the old FP-geometry bullet. Unifying claim, measured: layout cannot rescue you from numerical fragility.
  - **E. Heterogeneous compute** (the arc's finale; relocated from the performance group, answers reviewer feedback #6). SoA is the precondition for SIMD, GPU offload, and MMAP'd accelerators - exactly the book's point - and the Intro stops at one core's bandwidth. The reviewer's framing (10M-1B-node simulators *need* the GPU; APSP on a million nodes is 30 minutes vs 30 seconds) is **false by irrelevance** under the EBP discipline this arc just built: who cares if the inactive parts of the graph are stale when the active parts are current within the 33ms frame? You never needed to recompute 1B nodes - you needed the active cone current. The GPU earns its place only when the *active* working set alone exceeds one core's bandwidth inside the budget, not as a way to brute-force staleness away. The cost model (transfer bandwidth, kernel-launch latency) still gets the §4 dollars-and-cents treatment. *Builds on:* §7 (SoA), §4 (budget), §27 (working set), plus the C/D incrementality. *Measurement:* CPU vs SIMD vs GPU on one motion pass; the transfer/launch break-even size; and the EBP counter-measurement - active-set size vs frame budget, showing the GPU is unnecessary until the active set itself blows the one-core bandwidth budget. *Sidebar (Bjorn's, like the fission anecdote):* fixate on the conditions under which a problem occurs, not the problem. The CAP "tradeoff" dissolves the same way - organise partition usage to guarantee availability and consistency follows; the supposed fundamental limit was a consequence of accepting the framing. (Exact wording is Bjorn's to set - flag against framing-overclaim. Reviewed 2026-06-09: accepted, parked - "not a discussion for here or now"; keep the slot, Bjorn writes the line.)
    - *Built + measured (crate `code/heterogeneous`, dev box Ryzen 9 270; cross-machine pending; GPU is a labelled cost model, not measured - no GPU on the box, real run pending a GPU host, same stance as the Pi/i7/i3 columns).* SoA motion pass, scoped-thread parallel pass that matches the serial pass bit-for-bit (contract test). Findings: **(1)** one core's reach is the cache-hierarchy bandwidth staircase - ~190 GB/s in L1/L2 down to ~23 GB/s RAM-resident (the SoA loop autovectorizes, so SIMD is already in play). **(2)** the capstone: multi-core **plateaus at ~2.2x / ~50 GB/s** - 16 cores do no better than 8, because a bandwidth-bound pass saturates the memory channel at ~4 threads. The real ceiling of one big box is its memory bandwidth, not its core count, so the way to go faster is to *touch less data* (B and C), not add compute - you cannot out-core or out-GPU the memory channel. This subtly vindicates the whole arc: every chapter has been about touching less data, and E shows that is the only lever that scales. **(3)** active-set budget, the reframe measured: one core keeps **32M** elements current per 33ms frame, all cores **70M** - a few-million-cell active cone fits with room, a billion never gets recomputed, so the GPU is irrelevant to staleness. **(4)** GPU break-even (model): round-trip PCIe transfer alone (~1.5 ns/elem at an assumed 16 GB/s) exceeds the CPU all-core pass (~0.47 ns/elem), so offloading resident bandwidth-bound data loses; the GPU pays only when data is device-resident or arithmetic intensity is high. *Arc close:* columns are the precondition, but a default not a law - and so is the GPU.
  - *Thesis (the part no algorithm book states):* validation is cheaper than computation. The ECS/EBP coping mechanisms - a dirty set, a demand-prioritized deferred-work queue, patch-recompute under a memory ceiling - are practical acknowledgements of the dynamic impact of a change, not clever algorithms. That is the gap they fill.
  - *Demoted:* a 20-30 LOC parallel SSSP-to-all-nodes APSP (distance + backtracking matrix, dirty-row update) survives only as an optional sidebar ("nothing novel here, look if you are interested"), not a load-bearing project. The pivot-table case now carries the memory-pressure lesson APSP's N-squared matrix used to.

### Group E - The team-scale layer  *(criterion: maintainability)*

<!-- folded into the finale, chapter 57 (what_cannot_happen); no standalone
     chapter was written. -->

- **The social layer.** Code review, ownership transfer, deprecation policy, runbooks. "Onboardable because the data is visible" is one bullet; the lone maintainer, the silent deprecation, the unwritten convention are where every criterion above degrades fastest under turnover. *Builds on:* §41 (deferred abstraction), §42 (you can only fix what you wrote), §43 (tests are systems). *Measurement:* none - honest prose, the one chapter that is openly not measured. Natural closer.

## Dependency sketch (DAG)

Most gaps are independent of each other and depend mainly on Intro chapters, so the order is largely a teaching choice, not a hard DAG. The one internal spine:

- Crash consistency → Observability (both lean on §37 log + §35 boundary; recovery before you watch it run).
- Schema evolution depends on Crash consistency only loosely (both touch §37); can stand alone.
- Determinism-under-parallelism and Hard-real-time are independent operations cuts.
- The Group D weekend-project spine (A→B→C→D→E) is a hard internal chain, built and read in order; heterogeneous compute (E) now lives at its end, not as a standalone format-calibration chapter.
- Group E (social layer) depends on nothing in Part II; it is the honest close.

## Recommended first step (format calibration)

<!-- DONE: the calibration chapter was written - chapter 52
     (flattening_is_compiling), head of the weekend-project spine. -->

As in PLAN.md's M3: write **one** Part II chapter fully (prose + 4-12 exercises + reference notes + measurement table) to validate that the "time in service" framing carries the same weight the "scale" framing did. **Proposed calibration chapter: A (expression evaluator)**, the head of the weekend-project spine. It is self-contained, measures the layout crossover cleanly, and de-risks the SoA-limit claim before B-E build on it; writing it also validates the chronological tease device that now carries the whole spine. Alternative: Crash consistency, if validating the operations spine matters more than the SoA-limits arc.

## Not in scope (explicit exclusions)

- Distributed / multi-node anything (monograph).
- The API-Compiler and request-scale CRUD architecture (monograph).
- A networking/rollback chapter (already pointed to Fiedler in §44).
- Turning the simulator into a product (out of both books).

## Gaps from the 2026-12-01 production review

Source: a production team's review of the Python edition
(`~/code/science/textbook-vs-lts.md`) and their RBAC rationale. One data
point, not ground truth: inspiration for exhibits we measure ourselves. The
multiplayer material from the same discussion moved to `~/code/one-world`.

Status 2026-12-21: items below that name a chapter (46, 37, 24, 12/17, 13/14,
18) were inputs to those chapters' writing. The Group B item ("Log outlives
the code", their #1 gap) remains live together with Group B.

Single-node, extend existing chapters:

- **Log outlives the code** (Group B; their #1 gap, and the undelivered
  extendibility front of §45). Version behaviour by identity; backfill fields
  at read time; self-retiring promotions; migration at load time with a
  defensive streaming reader; config read at boot is a hidden version axis (a
  cap or knob that changes replay); clean-shutdown snapshot shrinks the replay
  window to zero.
- **Recovery is a system** (§46): verifying replay (recompute and compare);
  boot is read-only until replay succeeds; strike counter persisted before the
  risky work; safe mode.
- **Replay must not re-send** (§46): fence effects whose send status is
  unknown; surface "outcome unknown".
- **Every store and every external input has a bound** and a defined overflow
  policy, chosen by what loss means (refuse for authorisation, drop-oldest for
  metrics; §24's three answers). Holzmann Power of Ten rule 3 approved as a
  quotation. Tests run inside production's resource envelope.
- Every wait has a deadline column (§12/§17).
- A failed call is a row: failure classes, policy table, `retry_at` column.
- A system can fail without failing the tick (§13/§14).
- What the log must not hold: redaction at write, sealed ticks (§37).
- Rotate at a snapshot (§37).
- Cancel is a message, not a delete (§18).
