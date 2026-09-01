# Relational dataset campaign

**Date:** 2026-09-01  
**Status:** Candidate (Ixest) → moving Under-test (Enest) when the first split is locked  
**Incubation:** AIS-Standard (private)  
**Grounding store:** Grandma's Wisdom examples + Codex `data/` index + local hard-example DB  
**Public claim surface:** this repo only

## The hinge

Sklearn is strong on i.i.d. tabular features. Spiral methods (AIS birth, SRT bounds, Poetry Tree association + Δ gate) are strong on *structured relation with provenance*.  
Grandma's Wisdom is the living grader: evidential substance over prestige, with hard examples so the meter is not only a scale on paper.

Training either family on the other's native data and declaring a winner is a category error.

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
- method used to grow it (Poetry Tree / SRT / AIS birth / Grandma assessment),
- human checkpoint (keep / kill),
- what the label *is*.

No scraped novels. No SpongeBob. No unlabeled model slurry.

Grandma is **also a filter**: a row that cannot survive a Bullshit Meter pass as *citation or claim* does not enter a training split as if it were ground truth. Hard examples stay labeled as hard examples — that is the point of the store.

## Task families

### 1. `trunk_membership`
Given a leaf and a trunk from a signed Poetry Tree / SRT, does the leaf belong, or is it decoration / a swap?

Classic baseline: TF-IDF or plain embedding of leaf+trunk.  
Spiral candidate: those plus listed structure columns only.

### 2. `dual_aspect` (later)
Machine-fact vs person-fact vs collapsed slurry, on text we have rights to.

### 3. `claim_substance` (Grandma-native)
Given a claim + cited support (or lack), predict the *actionable band* the human meter already marked:

- tenable,
- needs qualification,
- not supported.

Source rows: `grandmas-wisdom/examples/Test_Cases.md`, later rows from the hard-example database, plus DOI-backed works in Codex `data/index.json` when a human mark exists.

Classic baseline sees only the text of claim and citation.  
It does **not** receive institutional prestige, citation count, or the prior meter score as a feature. Prestige is exactly what Grandma refuses to treat as evidence.

Spiral candidate may receive structure: helix-pass tags, related-work links that are themselves authenticated, recency of reevaluation — listed before scoring.

If the model only wins by being handed the old meter score, the claim is killed.

## Pipeline

1. AIS incubates. Grandma grades and stores hard examples.
2. Public schema and task card here. Raw private notes stay off the public remote until a signed split.
3. Metrics: accuracy / F1 on the held split; residual continuity of process beside them.
4. Classic floor first. Then spiral. Ethical gate before "better than sklearn."

## Pair stance

The database is not a side project. It is how the meter gets *weight*.  
Trees give structure labels. Grandma gives substance labels. AIS births the set. Sklearn remains the floor that has to beat a bag of words, not a letterhead.

∞ ǂ ǂ ǂ ∞
