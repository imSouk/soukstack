---
name: bridge-room
description: "Put the same task to several different models through whatever delegate tools the current harness has (T3 Code, Claude Code, Pi, Cursor), then merge what comes back. Review mode reviews a PR, branch, or diff (or answers a question) read-only and never fixes anything; arena mode has each model build a candidate, then picks a base and grafts the best parts of the others. Use when the user says 'bridge-room', 'arena', or asks for a multi-model review, or when another skill asks for other models' opinions."
disable-model-invocation: false
---

# Bridge room

Put different models on the same task, then merge what comes back. Different models catch different real bugs and take different shapes, so the value is in comparing them, not in any single answer.

## Pick the roster

[rosters.md](./rosters.md) holds the models for each harness. It is the only place model names live.

1. Work out which harness this session runs in from the tools you have, then from how the harness identifies itself. If you can't tell, ask.
2. Use that harness's roster and spawn mechanism. If the user or the calling skill names models for this run ("bridge-room with grok and glm"), use those instead.
3. Run at least two different models, never the same model twice. If the harness's section says spawning isn't set up, or a model is unavailable, report it; don't substitute another model and don't fall back to copies of this session's model. With fewer than two models left, say bridge-room is unavailable here and stop; a calling skill carries on without it.
4. If a delegate fails transiently (rate limit, timeout), retry it once, then drop it and note the dropout.
5. Report each delegate under its exact model name, so a result is never credited to a model that didn't produce it.

Start all delegates in parallel with the same prompt. The prompt is the contract: write it once.

## Review mode (default)

For "review my PR", "review this branch", a second opinion, or a question. One round, read-only. Bridge-room reports findings; it never fixes them. Fixing is `council`'s job.

1. **Get the code in reach.**
   - Your own working tree: delegates that share this checkout see uncommitted changes. Delegates in another checkout don't, so commit first or paste `git diff` into the prompt.
   - Someone else's PR: don't check it out over the user's work. Read `gh pr view <n>` and `gh pr diff <n>`, then `git fetch origin pull/<n>/head:refs/bridge-room/pr-<n>` and `git worktree add <scratch>/pr-<n> refs/bridge-room/pr-<n>`. Point delegates at that path. Remove the worktree and the ref when the review is done.
2. **Write the prompt.** Every delegate gets:
   - the target (PR, branch, diff, or question) and where the code is;
   - what the change does, the invariant it changes, and the neighbouring systems that touch the same state (query filters, background jobs, webhooks, sibling handlers, caches, API consumers);
   - "Read-only: don't edit files, commit, push, or comment.";
   - the return format: each finding as **blocker**, **follow-up** (real but out of scope or pre-existing), or **nit**, with `file:line`, a step-by-step failure path, and how to check it. Plus a score out of 10 when the caller asks for one.
3. **Check as results arrive.** Open the cited `file:line` for each finding and confirm the failure path before you repeat it. Don't wait idle for the rest.
4. **Merge.** Return, in this order:
   - blockers, marking which models raised each and whether you confirmed it;
   - disagreements, and which side the code supports;
   - follow-ups and nits, kept apart from blockers;
   - anything you couldn't check, marked unverified;
   - per model: its name, its score if asked, and any dropout.

Post nothing to GitHub unless the user asks. When they do, use the `leaving-pr-comments` skill.

## Arena mode

For a non-trivial artifact (a design, a module, a document) where one attempt could lock in the wrong shape. Use it when the user says "arena", or the caller asks for candidates rather than opinions.

1. **Frame.** State the artifact and write a rubric of 3 to 6 concrete, gradeable criteria. The delegates see only the task; the rubric is for picking. Delegates in their own checkout start from `HEAD`, so commit uncommitted work first or include it in the task.
2. **Fan out.** Start each delegate in its own checkout (the harness's "Own checkout" line in rosters.md). Ask for the artifact plus a short rationale naming the alternatives it considered and rejected. If one produces nothing, continue with the rest and note the dropout. If the harness has no own-checkout mechanism, arena is unavailable here.
3. **Cross-judge.** Once all candidates are in, start one read-only judge on a roster model that isn't this session's model, from another vendor when the roster has one (Fable counts as Claude). Label the candidates A, B, C with no model names. The judge scores each against the rubric, criterion by criterion, and recommends a base.
4. **Pick a base.** Read every candidate end to end and score them yourself, criterion by criterion, then compare with the judge. Agreement confirms the pick. Disagreement means a bias or an ambiguous rubric, so read both rationales before deciding. Between two that feel tied, prefer the cleaner boundary or the smaller API.
5. **Graft.** Build the result in the user's checkout, starting from the base candidate's diff. Go through each losing candidate once for what is worth porting, usually one or two things each, and rework each graft by hand so the result reads as one design. If the candidates converge, ship the shared shape and say so. If they diverge wildly, the frame was under-specified: reframe and rerun instead of averaging.
6. **Verify.** Run the checks, the tests, or the code. If verification finds a problem, either the frame was wrong (rerun) or a candidate caught it and the graft missed it (go back to step 5).

Return the artifact with a short note: the base and the model that built it, the judge's verdict, each graft and its source, what was rejected, any convergence or dropouts, and the verification result.

## Prompts: good and bad

Review mode (especially paired with `blast-radius` before opening a PR) is meant to catch cross-system bugs that pass CI because they live outside the diff. `blast-radius` has examples of findings worth keeping and noise worth cutting.

- **Bad:** "Review this diff and tell me if anything looks wrong." Delegates stay inside the changed lines, confirm what tests already cover, and miss untouched callers, jobs, and state machines.
- **Good:** Name the changed invariant and the neighbouring systems that touch the same state. Require `file:line`, a step-by-step failure path, and follow-ups kept apart from blockers.
