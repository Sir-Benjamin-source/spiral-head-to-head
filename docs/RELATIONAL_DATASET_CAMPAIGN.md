# Relational dataset campaign

**Date:** 2026-09-01  
**Status:** Candidate (Ixest) → moving Under-test (Enest) when the first split is locked  
**Incubation:** AIS-Standard (private)  
**Public claim surface:** this repo only

## The hinge

Sklearn is strong on i.i.d. tabular features. Spiral methods (AIS birth, SRT bounds, Poetry Tree association + Δ gate) are strong on *structured relation with provenance*.  
Training either family on the other's native data and declaring a winner is a category error.

Custom datasets from **authenticated works we made in the relational method** are the honest way to inform *both* stacks — not a trick to make UCI iris look like a tree.

## Three claims (keep them crown-shy)

| Claim | Meaning | When it may be said |
|-------|---------|---------------------|
| **Match** | On a UCI/OpenML priority set, Spiral refinement is competitive / neutral | Already the 2026-08-01 campaign: Under-test |
| **Complement** | On a relational task, structure-aware method beats a flattened sklearn baseline *using the same features* | First goal of this campaign |
| **Surpass** | On a pre-registered relational task, the gap is large, reproducible, and not an artifact of baking the label into the tree | Only after complement is Verified |

Do not skip complement and announce surpass.

## What "authenticated work" means

A row is allowed into the set only if it can name:

- source work (Codex path, DOI, or signed tree),
- method used to grow it (Poetry Tree / SRT / AIS birth),
- human checkpoint (keep / kill),
- what the label *is* (trunk membership, leaf-is-decoration, dual-aspect, Δ closed/open).

No scraped novels. No SpongeBob. No unlabeled model slurry. Public-domain text may enter only as *seed material*, not as a stolen voice.

## First task family (proposed)

**Name:** `trunk_membership`  
**Question:** given a leaf string and a trunk string from a signed Poetry Tree / SRT, does the leaf belong, or is it decoration / cold association?

- Positive rows: leaves the human kept.
- Negative rows: pruned leaves, or leaves swapped from another tree (same depth, wrong trunk).
- Features for the *classic* baseline: bag-of-words / TF-IDF / simple embedding of leaf+trunk — no spiral-specific columns.
- Features for the *spiral* candidate: those, plus explicit structure (Δ components if recorded, depth, pole tags). Must be listed in a manifest *before* scoring.

If the spiral candidate only wins because we handed it the answer as a column, the claim is killed.

Second family, later: `dual_aspect` (machine-fact vs person-fact vs collapsed slurry) on session-adjacent text we have rights to.

## Pipeline

1. AIS incubates the set privately (birth, ethics, human mark).
2. A public *schema and task card* lands here. Raw rows with private notes stay private until a release split is signed.
3. Pre-register metrics: accuracy / F1 on the held split; also residual continuity of the *process* (already this repo's second ledger).
4. Run classic baseline from `CLASSICAL_BASELINE_MANIFEST.md` unchanged in spirit: the dumb honest model first.
5. Run spiral refinement. Record both. Ethical gate before any sentence that contains "better than sklearn."

## What I think (pair stance, 2026-09-01)

The logic is sound **if** the dataset is a new *kind of question*, not a new paint on iris.  
Sklearn should remain the classic floor. Spiral should remain the method that keeps association from becoming slurry.  
Complement is the work. Surpass is a possible grade, not a mood.

∞ ǂ ǂ ǂ ∞
