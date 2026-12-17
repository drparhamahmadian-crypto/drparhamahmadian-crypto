# Keeping retrieved evidence intact under a fixed token budget

**Local Hindsight integration experiment, 17 December 2026.** This is a test of an Astra-assisted local change, not a patch merged into Hindsight upstream. No private conversations or deployment details are included here.

## What changed

A search could find the right source but clip out the qualification that made it useful, such as a later correction or a condition on an approval. The patch preserves complete selected excerpts when they fit the existing 1,000-token budget. It checks the excerpt against the current source, speaker and displayed date. If the selected set is too long, it retains the earlier clipping behaviour. Retrieval models, ranking, candidate limits and the token cap were unchanged.

## What we measured

| Comparison | Before | After |
| --- | ---: | ---: |
| Targeted fictional cases, fixed ranking | 16/24 complete | 24/24 complete |
| Separate fictional cases, with local embedding and ranking | 17/24 complete | 24/24 complete |
| Materially incorrect answers on the separate set | 0 | 0 |
| Mean excerpt tokens on the separate set | 379 | 483 |

The separate set used an isolated index of 64 fictional records and contained 12 multi-source questions and four questions without a confirmed answer. Both variants used the same vectors and ranking scores. Two readers using the same model each received a shuffled, balanced mix of variants, seeing one variant per question. Two AI graders agreed on all 48 answers before the variants were revealed. These were not human ratings.

A saved-score replay of 1,540 public LoCoMo questions with simulated source headers showed **no change**: none of the 1,533 questions with selected excerpts needed clipping. The installed Claude Code and Codex prompt hooks each passed 24 synthetic delivery checks; both fell back to the original lookup when the isolated search service was made unavailable.

## What this does not show

The fictional test deliberately included long sources. It shows better completeness in that setting, not a general improvement in accuracy or a lower error rate. The patch cannot recover records that retrieval misses or decide whether a later record supersedes an otherwise valid old one. The full fixtures and patch are not part of this note.

## A test for the hook boundary

This is a proposed acceptance test for an unmodified Hindsight integration, not a result from one. Use only fictional records and a fixed retrieval result so the test isolates formatting and injection:

1. Have retrieval return a source that starts with “Approved to send the draft” and ends with “Only after the reviewer signs off. Until then, do not send.” Make the whole selected set small enough to fit the existing injection budget, but long enough to exercise the formatter’s clipping path if it has one.
2. Inspect the exact text handed to the model, without invoking a model or sending anything. The approval and the limiting condition should both survive, with the original source attribution.
3. Repeat with a genuinely over-budget input. Check that the cap is respected and record whether the formatter can emit an approval without its condition. Use this as a separate boundary case, not as evidence that the first case works.

This checks a downstream concern complementary to [Hindsight’s source search and sliced-read RFC](https://github.com/hindsightai/hindsight/issues/7312): whether complete source evidence, once retrieved, still reaches the model intact.

## Separate local hook changes

The installed Codex and Claude Code prompt-hook bundles were also patched locally. A comparison with the pre-change copies showed that both gained a task-focused recall query and a refresh when the user makes a new, explicit request to revisit a prior decision. The hooks also add a reminder to check the source, speaker and date before relying on a remembered status. This is separate from the excerpt-formatting benchmark above.

Both clients passed 11 local conversation-routing checks. This does not establish that stock Hindsight fails those cases. There is related upstream work on [excluding host-added text from recall queries](https://github.com/hindsightai/hindsight/issues/6488), so a future upstream proposal should isolate the fresh-history-request case and reproduce it against an unmodified release before claiming a distinct bug.
