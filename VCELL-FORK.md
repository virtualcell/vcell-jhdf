# Why this fork exists

VCell's spatial (PDE) export writes an HDF5 dataset of a run's full extent and fills it one
timepoint at a time, so memory stays flat however large the export is. jHDF could not write a
dataset without holding all of it in memory, so VCell kept a native HDF5 binding solely for that.

The missing capability was written and **contributed upstream**. This fork exists only to let VCell
run on it while that contribution is reviewed. **It is meant to be temporary.**

## Upstream

| | |
|---|---|
| Issue | https://github.com/jamesmudd/jhdf/issues/654 |
| Pull request | https://github.com/jamesmudd/jhdf/pull/865 |
| VCell tracking issue | https://github.com/virtualcell/vcell/issues/1964 |

## What is in here that is not upstream

Two pieces, deliberately kept as separate branches so the first can be reviewed on its own:

- **`feature/incremental-chunk-writing`** — a `ChunkProvider` asked for one chunk at a time.
  **This branch is the head of upstream PR #865.**
- **`feature/streaming-chunk-writing`** — the above, plus a `StreamingDataset` the application
  pushes chunks into as data arrives. This is what VCell actually uses.

## What this is based on, exactly

`34e8c90a`, upstream master as of 2026-08-17. That is **not** the `v0.13.0` release: it is 34 commits
past it, because a contribution should be built on master rather than on a tag.

`build.gradle` there still declares `version = '0.13.0'` — upstream does not bump it after a release —
which is where the tag name comes from. So read `0.13.0-VCELL-1` as *"the 0.13.0 line, plus unreleased
upstream master, plus VCell's changes"*, not as *"the 0.13.0 release plus VCell's changes"*.

Those 34 commits are 13 dependency bumps, their merges, and one functional upstream change,
**"Add flat slice dataset access"**. VCell ships that too. If a release appears containing #865, this
fork should be retired rather than re-tagged.

## What VCell consumes

The tag, never a branch:

```xml
<groupId>com.github.virtualcell</groupId>
<artifactId>vcell-jhdf</artifactId>
<version>0.13.0-VCELL-1</version>
```

Tags follow `<upstream version>-VCELL-<n>`, matching
[vcell-jsbml](https://github.com/virtualcell/vcell-jsbml). JitPack builds them on demand.

## The invariant, and how it breaks

**What VCell ships must contain what was proposed upstream.** If review of #865 changes that
branch, the tag VCell is pinned to no longer contains it, and the two quietly diverge — which is
how [vcell-jsbml drifted](https://github.com/virtualcell/vcell/issues/1978) far enough to need its
own catch-up plan.

Check it at any time:

```bash
git fetch origin
git merge-base --is-ancestor \
    origin/feature/incremental-chunk-writing \
    0.13.0-VCELL-1 && echo "pin contains the upstream PR" || echo "DRIFTED"
```

## When #865 changes

1. Update `feature/incremental-chunk-writing` (this is PR #865's head, so pushing updates the PR).
2. Rebase `feature/streaming-chunk-writing` onto it.
3. Tag `0.13.0-VCELL-<n+1>` on that branch and push the tag.
4. Bump `jhdf.version` in VCell's root `pom.xml`.
5. Re-run the check above.

## When it is released upstream

Point VCell's `vcell-core/pom.xml` back at `io.jhdf:jhdf`, restore the `jhdf.version` property to
the released version, and archive this fork. Nothing else in VCell depends on it.
