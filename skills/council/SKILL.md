---
name: council
description: "Scored multi-model review loop: run a bridge-room review, fix what holds up, and review again until every model scores at least 9/10 or 3 rounds pass, then record the scores in the PR description. Use when the user says 'council'."
---

# Council

Council is `bridge-room` review mode in a loop, with fixes between rounds. The roster, the reviewer prompt, and how results are checked and merged all come from the `bridge-room` skill; council adds the fixing, the scores, and the stopping rule.

## Before round 1

Address outstanding PR comments, fix known issues, and run the relevant checks. Give council the updated implementation; don't defer known fixes until reviews return. If the user wants to discard the implementation and explore new ideas, skip fixes to code being replaced. If the work has an open PR, check it is still open before each round.

## Each round

1. Run `bridge-room` in review mode on the current state, asking each model for a score out of 10 alongside its findings. If bridge-room is unavailable in this harness, say so and stop; don't run council on copies of one model.
2. From round 2 on, add a record of every earlier finding and what happened to it: fixed (where), or rejected (why). Tell reviewers not to raise a rejected finding again without new evidence.
3. As results arrive, check each finding against the code and decide whether to fix it. Don't edit files while a delegate still reviews the same checkout.
4. Fix the blockers you agree with. Out-of-scope findings don't block; list them as follow-ups. Fight to keep scope limited: repeated reviews should not grow the change.
5. A score counts toward the stopping rule only if that reviewer listed no blocker you confirmed. If the user marks a delegate as non-blocking, don't wait for it; treat a late result as feedback and don't record its score.

One full review pass is one round. A fresh review after fixes starts a new round.

## When to stop

Stop when every model's counted score is at least 9/10, or after 3 rounds. The user can override either inline, e.g. "council, score 8, max 2". At the round limit, stop and report the remaining findings instead of looping.

## Record the result

If the work has a PR, edit its description to add this section at the end. Don't post a comment for it.

```markdown
## Council review

Rounds: 2

| Model | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus 5.5 | 7/10 | 9/10 |
| GPT 6.2 Sol | 8/10 | 10/10 |
| Gemini 4 Neon | 8/10 | 9/10 |
```

Use the exact model names bridge-room ran. If a model gives no score, write `no score`; if it dropped out, write `dropped`. Don't invent a score. If there is no PR, put the same table in the final reply only.
