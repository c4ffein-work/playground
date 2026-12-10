# scotch/scotch: counting coarse edges before filling them in `dgraphCoarsen()`

Three alternative patches for <https://gitlab.inria.fr/scotch/scotch>, each
one commit on `master` at `275a9212` (v7.0.18).

They were written and tested by Claude, an AI model. No human had reviewed
them when this page was written. Read them as a proposal to check, not as
finished work. What was verified, and what was not, is listed below.

> **Résumé.** Trois variantes d'un même commit, chacune applicable seule sur
> `master`. Toutes introduisent `dgraphCoarsenEdgeCt()` et factorisent le
> code dans un fichier gabarit `dgraph_coarsen_edge.c`, sur le modèle de
> `graph_coarsen_edge.c`. Elles ne diffèrent que par le sort de l'ancien
> chemin non compact : conservé derrière un drapeau et utilisé par les
> méthodes multi-niveaux (1), conservé mais inutilisé (2), supprimé (3).
> La variante 1 est celle qui répond à la demande au plus près.

## The problem

In the centralized `graphCoarsen()`, when several threads build the coarse
graph, each thread can first run `graphCoarsenEdgeCt()` to count the coarse
edges it is about to create. A scan over these counts gives every thread
the exact start of its slice of the coarse edge array, so the array has no
holes and the coarse graph is compact.

`dgraphCoarsen()` has no such thing. With more than one thread per process,
slices start at offsets derived from upper bounds, the edge array has holes,
and the coarse graph is not compact (`DGRAPHHASVENDLOC`, separate
`vendloctab`).

The request was a commit that brings the feature to `dgraphCoarsen()` in a
similar way, with the code factored as it is in `graphCoarsen()`.

## Three proposals

The three share the same engine, described in the next section. They differ
only in what becomes of the former upper-bound path. They are alternatives:
apply one.

| | Directory | Former non-compact path | Parallel multilevel methods | Diff |
|---|---|---|---|---|
| 1 | [`2026-12-10-dgraph-coarsen-edge-count`](2026-12-10-dgraph-coarsen-edge-count) | kept, behind a new `DGRAPHCOARSENNOCOMPACT` flag | set the flag, as their centralized counterparts do: behaviour unchanged | 9 files, +594 −313 |
| 2 | [`2026-12-10-dgraph-coarsen-compact-default`](2026-12-10-dgraph-coarsen-compact-default) | kept behind the flag, which nothing sets | work on compact coarse graphs | 7 files, +588 −309 |
| 3 | [`2026-12-10-dgraph-coarsen-always-compact`](2026-12-10-dgraph-coarsen-always-compact) | removed, with the data that only it needed | work on compact coarse graphs | 6 files, +557 −373 |

Patch files, for `curl … | git am`:

- 1: <https://raw.githubusercontent.com/c4ffein-work/playground/main/patches/scotch__scotch/2026-12-10-dgraph-coarsen-edge-count/0001-Count-coarse-edges-to-build-compact-graphs-in-thread.patch>
- 2: <https://raw.githubusercontent.com/c4ffein-work/playground/main/patches/scotch__scotch/2026-12-10-dgraph-coarsen-compact-default/0001-Build-compact-coarse-graphs-by-default-in-threaded-d.patch>
- 3: <https://raw.githubusercontent.com/c4ffein-work/playground/main/patches/scotch__scotch/2026-12-10-dgraph-coarsen-always-compact/0001-Always-build-compact-coarse-graphs-in-threaded-dgrap.patch>

In all three, `SCOTCH_dgraphCoarsen()` returns a compact coarse graph
whatever the number of threads, and `test_scotch_dgraph_coarsen` checks it.

### Which one

**Proposal 1**, unless larger runs say otherwise.

It is the one that does what `graphCoarsen()` does. There, counting is the
default, and the multilevel methods (`bgraphBipartMl()`, `kgraphMapMl()`,
`vgraphSeparateMl()`) opt out with `GRAPHCOARSENNOCOMPACT`, presumably
because a coarse graph that lives for one multilevel descent is not worth
a second pass over the fine adjacency. Proposal 1 makes the same choice
for `bdgraphBipartMl()` and `vdgraphSeparateMl()`, the only two internal
callers of `dgraphCoarsen()`, so the parallel multilevel methods build the
same non-compact coarse graphs as today.

The measurements below give no reason to go further. Counting makes a
coarsening call 33 to 63 % slower on this machine. Whole `dgord` and
`dgpart` runs could not tell the proposals apart, but with two processes
they spend only a few percent of their time in `dgraphCoarsen()`, so they
could hardly have. What compact graphs do buy is memory: 5 to 32 % of the
coarse edge arrays were holes. Whether that is worth the second pass is a
question for graphs and process counts far beyond what was run here.

The three proposals are steps along one line, each more committal than the
last. Going from 1 to 2 means removing the flag from two calls. Going from
2 to 3 means deleting the path nobody takes any more.

## What the three have in common

### One template, three routines

`dgraphCoarsenBuildAdj()` and the two vertex loops that called it become a
template file, `dgraph_coarsen_edge.c`, included three times by
`dgraph_coarsen.c`, as `graph_coarsen_edge.c` is by `graph_coarsen.c`:

| Macros defined | Routine generated | Role | Centralized counterpart |
|---|---|---|---|
| `DGRAPHCOARSENEDLOTAB` | `dgraphCoarsenEdgeLl()` | build; fine graph has edge loads | `graphCoarsenEdgeLl()` |
| none | `dgraphCoarsenEdgeLu()` | build; fine graph has no edge loads | `graphCoarsenEdgeLu()` |
| `DGRAPHCOARSENEDGECOUNT` | `dgraphCoarsenEdgeCt()` | count only | `graphCoarsenEdgeCt()` |

All three take `(coarptr, thrdptr)` and process the range of local coarse
vertices described by a `DgraphCoarsenThread` block. The block gains the
distributed counterparts of fields of `GraphCoarsenThread` (`coarhashtab`,
`coarvertlocbas`, `coarvertlocnnd`, `coaredgelocbas`, `scantab[2]`), plus
one that only makes sense in the distributed case (`ercvdsptab`, see
below). Like `coaredgebas` in the centralized code, `coaredgelocbas` is the
start index on entry and the after-last index, or the count, on return.

`dgraphCoarsenBuildSeq()` and `dgraphCoarsenBuildThr()` are reduced to
filling such a block and calling these routines.

### What the distributed count routine has to cope with

Two things do not exist in the centralized case.

- The second vertex of a multinode may live on another process. Its
  adjacency is then read from the receive array `ercvdattab`, and a
  per-neighbor receive index is advanced. The count pass therefore runs on
  a copy of the thread's receive indices, so that the build pass starts
  from the original ones.
- The build pass rewrites `multloctab[].vertglbnum[1]` for such multinodes,
  from the encoded edge index to the global vertex number. The count pass
  must leave the multinode array untouched, and does: that rewrite, like
  every write to graph data, is under `#ifndef DGRAPHCOARSENEDGECOUNT`.

In count mode the routine writes nothing but the hash table and the copied
receive indices.

### `dgraphCoarsenBuildThr()`

Each of the `thrdmin` working threads:

1. computes its receive indices in `ercvdattab` for every neighbor, as
   before;
2. counts its coarse edges with `dgraphCoarsenEdgeCt()` on a copy of these
   indices;
3. takes part in a `threadScan()` over the counts, which yields the start
   of its edge slice;
4. resets its hash table and builds its slice with `dgraphCoarsenEdgeLl()`
   or `dgraphCoarsenEdgeLu()`;
5. takes part in the final `threadReduce()` (sums, maximum degree, return
   value), as before.

Processes may have different numbers of threads, so a context can hold
idle threads beyond `thrdmin`, and a working thread can fail to allocate
its hash table. `threadScan()` and `threadReduce()` are collective, so
every thread reaches both on every path, contributing a zero count. The
former `goto fail` labels disappear in the process.

With `SCOTCH_DEBUG_DGRAPH2`, two new checks: the scan total must fit in
the edge array before anything is written, and each thread must build as
many edges as it counted.

### Smaller changes that come with it

- **`SCOTCH_dgraphCoarsen()`** (proposals 1 and 2) now passes only the
  folding flags and `SCOTCH_COARSENNOMERGE` down, as `SCOTCH_graphCoarsen()`
  does with `flagval & GRAPHCOARSENNOMERGE`. It used to pass `flagval`
  whole, which would have let a caller set the new internal flag through
  the public interface. No public constant is added for it; the centralized
  flag has none either.
- **Hash table leak.** `dgraphCoarsenBuildSeq()` no longer leaks its hash
  table when a debug check fails.
- **`coargrafptr->edgelocsiz`** is no longer written by the last thread
  while the other threads may still read it in their debug checks.
- **Maintenance manual.** `doc/src/maint/m_c.tex` gains a subsection on how
  the coarse adjacency is built.

### Left alone on purpose

- **Edge array allocation.** As in `graphCoarsen()`, the coarse edge arrays
  are still allocated from the upper bound and shrunk with `memRealloc()`
  once filled. The count removes the holes. It does not make the first
  allocation smaller.
- **`dgraphCoarsenBuildSeq()` and `dgraphCoarsenBuildThr()`.** The
  centralized code has one routine for both cases. The distributed code had
  two and keeps two, with the same few lines at the end of each.
- **Message format** (proposals 1 and 2). Each neighbor still prefixes its
  adjacency data with `2 * (thrdmin - 1)` values, of which the count path
  uses only the slot start indices. Keeping the layout means the two paths
  cannot disagree on it.

## How the three differ

**Proposal 1** adds `DGRAPHCOARSENNOCOMPACT` (`0x1000`, the value of its
centralized counterpart). When it is set and `thrdmin` is greater than one,
`dgraphCoarsenBuildThr()` skips the count and the scan and takes its start
index where it took it before: from the prefix sums of upper bounds
computed in `dgraphCoarsenBuild()` and the edge sums sent by neighbors.
`vendloctab` is allocated and `DGRAPHHASVENDLOC` set only in that case. The
flag is discarded when `thrdmin` is one. `bdgraphBipartMl()` and
`vdgraphSeparateMl()` set it.

One thing differs from the centralized code here. `graphCoarsen()` feeds a
single `threadScan()` with either the exact count or an upper bound that
each thread computes for itself. Proposal 1 keeps the existing distributed
mechanism for the non-compact case instead, so two ways of computing start
indices sit side by side. Merging them would mean replacing the sums that
neighbors send with a per-thread bound, which is a larger change to code
that works, and it was not attempted.

**Proposal 2** is proposal 1 without the changes to `bdgraph_bipart_ml.c`
and `vdgraph_separate_ml.c`. The two files are untouched, the flag exists
and nothing sets it. The multilevel methods get compact coarse graphs, and
`dgraphFold()` skips its call to `dgraphCompact2()`.

**Proposal 3** removes the flag and everything that served only the
non-compact path: the `edgelocsum` field and its computation in
`dgraphCoarsenBuild()`, the allocation of `vendloctab`, and the edge sums in
the adjacency messages, whose header shrinks from `2 * (thrdmin - 1)` to
`thrdmin - 1` values per neighbor. `dgraphCoarsen()` then always yields a
compact graph, which is where it departs from `graphCoarsen()`.

## Measurements

One 4-core virtual machine (Xeon 2.3 GHz), GCC 13.3, Open MPI 4.1.6,
CMake `Release` builds. Two graphs: a 100×100×100 grid (1,000,000 vertices,
5,940,000 arcs) and the nodal graph of a hexahedral mesh (226,981 vertices,
5,702,760 arcs). This is small and oversubscribed. Take the numbers as an
order of magnitude.

**One coarsening call.** `SCOTCH_dgraphCoarsen()` without folding, matching
included, in seconds, best of 27 calls. Proposal 2 runs the same code as
proposal 1 here.

| Graph, processes × threads | Original | 1, flag set | 1, default | 3 | Holes in the original edge array |
|---|---|---|---|---|---|
| mesh, 2 × 2 | 0.0418 | 0.0430 | 0.0677 | 0.0754 | 24.7 % |
| mesh, 1 × 4 | 0.0656 | 0.0674 | 0.1068 | 0.1036 | 32.3 % |
| grid, 2 × 2 | 0.0430 | 0.0409 | 0.0593 | 0.0564 | 4.6 % |
| grid, 1 × 4 | 0.0548 | 0.0517 | 0.0731 | 0.0718 | 6.7 % |

The non-compact path of proposal 1 costs what the original costs. Counting
adds 33 to 63 %. Removing the upper-bound machinery (3 against 1, default)
gains nothing measurable. The compact graphs have no holes in any run.

The "flag set" column cannot be reached through the public interface of the
patched library, which filters the flag. It was measured with a scratch
build of `library_dgraph_coarsen.c` that lets it through.

**Whole programs.** Wall-clock seconds, MPI start-up and graph loading
included, minimum / median over 9 runs (7 for the last two rows), the four
builds interleaved.

| Run | Original | 1 | 2 | 3 |
|---|---|---|---|---|
| `dgord`, mesh, 2 × 2 | 2.39 / 2.47 | 2.35 / 2.47 | 2.38 / 2.48 | 2.37 / 2.48 |
| `dgpart 8`, mesh, 2 × 2 | 1.74 / 1.86 | 1.76 / 1.90 | 1.84 / 1.94 | 1.83 / 1.89 |
| `dgord`, grid, 2 × 2 | 7.41 / 8.14 | 7.50 / 8.42 | 7.60 / 7.95 | 7.79 / 8.29 |
| `dgpart 8`, grid, 2 × 2 | 2.22 / 2.25 | 2.16 / 2.22 | 2.20 / 2.35 | 2.22 / 2.34 |
| `dgord`, mesh, 1 × 4 (control) | 3.34 / 3.37 | 3.27 / 3.38 | 3.36 / 3.48 | 3.28 / 3.40 |
| `dgpart 8`, mesh, 1 × 4 (control) | 2.37 / 2.43 | 2.36 / 2.55 | 2.37 / 2.48 | 2.36 / 2.42 |

These runs say little about the choice, and it is worth seeing why.

With two processes, only the first separator or bipartition is computed in
parallel. On the mesh, `dgraphCoarsen()` is called six times per process,
for one multilevel descent, after which each process works alone on a
centralized graph. Going by the table above, counting should then add
about 0.05 s to proposals 2 and 3 on the mesh, which is 2 to 3 % of the
run times in the first two rows.

The last two rows are a control. With a single process, `dgord` and
`dgpart` switch to sequential mode at once and never call
`dgraphCoarsen()`, so the four builds run the same code. Their medians
still differ by up to 5 %.

On the 2 × 2 rows the builds differ by at most 6 % on minima and 5 % on
medians, which is what the control shows for no difference at all. The
runs of a single build spread by up to 30 %. So these runs show that
nothing broke and that the effect on a whole program is a few percent at
most at this scale. They cannot rank the proposals.

## What was checked

Unless stated otherwise, each item was run on the three commits exactly as
exported here.

- **The patches apply.** Each series was applied with `git am` to a fresh
  checkout of `275a9212`. The resulting tree is identical to the tree that
  was tested.
- **Builds.** CMake `Debug` (`-Wall`, which defines `SCOTCH_DEBUG_ALL`) and
  `Release` (`-Wall -Wextra`): no warning in `dgraph_coarsen.c` or
  `dgraph_coarsen_edge.c`. `dgraph_coarsen.c` also compiles without warning
  in a configuration without threads and with `-DDGRAPHCOARSENNOTHREAD`,
  and proposal 1 was built in full without threads. An earlier revision of
  proposal 1 was built with the classic `Makefile`, where touching the
  template rebuilds `dgraph_coarsen.o` and nothing else.
- **Test suite.** `ctest -R "dg|_par|parmetis"` with
  `SCOTCH_PTHREAD_NUMBER=3`: 29 of 29 pass for proposal 1 (built without
  the ParMETIS shim), 34 of 34 for proposals 2 and 3.
- **The new test catches the old behaviour.** The compactness check added
  to `test_scotch_dgraph_coarsen` passes on the patched libraries with 1
  and 3 threads. On the unpatched library it passes with 1 thread and fails
  with 3.
- **Same coarse graphs as before.** A harness dumps the coarse graph in a
  layout-independent form (sorted adjacency, loads, multinodes) and
  compares it, process by process, with what the unpatched library builds
  with one thread. Each case is one graph, process count (2 to 5), load
  pattern, seed and folding mode, run with 1, 3 and 5 threads, with the
  flag set, and with different thread counts on different processes, on
  `Debug` builds with all internal checks on.
  On the final commits, proposal 3 gives identical graphs in 79 of 79
  cases. Proposal 1 does in 79 of 79 through a scratch entry point that
  lets the flag through, so that both paths are exercised: the flag yields
  a non-compact graph in the 34 cases without folding, and folding
  compacts it in the other 45. It also does in 20 of 20 through the real
  `SCOTCH_dgraphCoarsen()`, where the flag is ignored. Proposal 2 has the
  same coarsening code as proposal 1. No run that should be compact left
  a hole.
- **AddressSanitizer and UndefinedBehaviorSanitizer.** Eight harness
  configurations, then `dgord` and `dgpart 5` on two graphs with
  3 processes × 3 threads, where the multilevel methods take the
  non-compact path in proposal 1 and the compact one in proposals 2 and 3.
  No report for any of the three.
- **ThreadSanitizer.** Proposals 1 and 3, four harness configurations each
  (2 and 3 processes, 3 and 4 threads, with and without folding), and two
  more through the non-compact path of proposal 1. Every report is inside
  Open MPI: lock-order inversions at start-up, and one inversion and one
  data race under the two concurrent folds of `dgraphFoldDup()`. None
  mentions the routines that build the coarse graph, and the unpatched
  library gives the same reports on the same runs.
- **Maintenance manual.** `m.tex` was typeset the way its `Makefile` does
  it (`latex` three times, then `dvipdf`, TeX Live 2023) for the unpatched
  tree and for each version of the new text. No error, and the same
  warnings in all cases. The new subsection, 7.2.2, was read on the
  rendered page.
- **Second reading.** A second AI instance was given the commits of
  proposals 1 and 3, the Scotch sources and the style guide, and asked to
  look for defects on its own. It found no correctness defect. Its remarks
  led to the public flag filter, the two extra debug checks, the provenance
  lines of the new file header and corrections to the manual text. What it
  raised and was not acted on is under "Not done".

## Conformance to the maintainer's guide

The rules of `doc/src/maint/m_n.tex` were checked on every added or changed
line, with a script calibrated on unmodified Scotch files and then by
reading.

- Two-space indentation, no tabs, no trailing blanks (`git diff --check`
  is clean).
- Line comments start at column 50, or one space after longer code.
  Terminators of consecutive commented lines are aligned. Comment text is
  capitalized and has no final period.
- Block comments use the `/* … ** … */` form, structure comments `/*+ … +*/`.
- Names follow the radical-and-suffix scheme (`coaredgelocbas`,
  `coarvertlocnnd`, `ercvdsptab`, `scantab`).
- `return (x)`, no `goto`, static prototypes in `dgraph_coarsen.h`,
  commented `#endif`, numbered `internal error (n)` messages.
- File headers: date stamps moved to 10 dec 2026 in every touched file.

Three things the maintainer will want to adjust:

- **Commit messages.** Scotch commits are a subject line and nothing else.
  These carry a body and two trailer lines naming the AI model and session.
  Keep the subject, drop the rest as you see fit.
- **Header of the new file.** Its author and date lines are copied from
  `dgraph_coarsen.c`, where the code comes from. Who should be listed for
  the template is not for a patch to decide.
- **Dates and version.** The stamps use the date the patches were cut and
  the `7.0` series.

## Applying

```sh
git clone https://gitlab.inria.fr/scotch/scotch.git && cd scotch
git checkout -b dgraph-coarsen-edge-count 275a9212
curl -L <raw URL of one of the three patches above> | git am
```

or, from a checkout of this repository,
`scripts/apply-patch.sh patches/scotch__scotch/<directory> /path/to/scotch`.

## Not done

- **No run at scale.** Everything ran on 4 cores, with at most 5 processes
  and 1,000,000 vertices. The choice between the proposals is a choice
  between time and memory at sizes that were not measured.
- **Documentation files.** The PDFs shipped in `doc/` were not
  regenerated. The user's guide is unchanged, since what it says of
  `SCOTCH_dgraphCoarsen()` does not mention compactness.
- **One mechanism for start indices.** Described under proposal 1.
- **The end of `dgraphCoarsenBuildSeq()` and `dgraphCoarsenBuildThr()`**
  still repeats a few lines. It did before.
- **A field name.** `ercvdsptab` exists in both `DgraphCoarsenData` (per
  neighbor, shared) and `DgraphCoarsenThread` (per neighbor, per thread).
  The second could be renamed.
