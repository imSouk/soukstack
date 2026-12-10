---
name: blast-radius
description: "Find what a change could break somewhere else before it ships, beyond the diff, and prove the one fact it's safe because of by running real code instead of writing it up. Use for 'blast radius of X', 'what could this break', or reviewing a small diff you don't trust."
disable-model-invocation: false
---

# Blast radius

Companion to `how` and `why`. `how` tells you what the code does. `why` tells you why it's shaped that way. Blast radius tells you what it breaks somewhere else.

Listing the callers is not the job; grep finds those in seconds. The job is the breakage grep won't show you.

This skill is read-only. The only thing you write is the proof script in step 5, and it lives in scratch space, not the repo.

## Cross-cutting changes

A change is cross-cutting when it touches a shared invariant or a path other systems depend on: DB migrations or query filters, auth, billing or webhooks, background jobs, shared state or caches, or API contracts. `file-pr` runs this skill for those, and step 6 brings in other models for them.

## Don't trust your own writeup

A blast-radius writeup that sounds right is worthless. It reads as convincing whether or not it's true. So don't hand back the writeup. Find the one or two facts the whole thing depends on and prove them by running code.

### How sure are you

For each fact the change's safety depends on, and for each risk, get it as far down these levels as is cheap, and say which level it stopped at.

1. You said so. Worthless on its own.
2. You pointed at the line. A real `file:line`, or the library's own source.
3. You showed the bad case can't happen. You walked the failure step by step and it doesn't reach.
4. You ran it. A script or test that calls the real code and fails loud if you're wrong.
5. You reproduced it in the running app.

Step 4 is usually one small script that imports the same library the app ships and calls the exact function you're worried about.

## Steps

1. Read the change. The diff, the symbols it adds, changes, and deletes, and what it now does differently, including the part the diff doesn't spell out. If there is a PR, read it and its commits.
2. Find the one fact it's safe because of. Most changes that look risky are safe because of a single fact, like "this call only drops already-dead cache entries and does nothing else". Find that fact. If it holds, most risky cases are cleared at once. Spend your time here, not on a long list of maybes.
3. Look where grep stops. Read the source of the library you call, and check its pinned version and any local patch. Work out when things run: async ordering, unmount and teardown, the framework's lifecycle. Follow what a symbol search misses: the JSON an API returns, a DB column, a wire format, another language reading the same bytes, a feature flag, code three hops downstream.
4. Be honest about each risk. Give it a real chance of happening and a real cost if it does. Keep the risks you confirmed. List the ones you checked and cleared separately. Cite a real `file:line`, a search that finds nothing is still an answer, and never make up a caller or an API.
5. Prove the one fact. Write a script or test that runs the real code, in the session's scratch directory, run it, and paste the script and its output into the writeup. Delete it afterwards. If it's worth keeping as a regression test, offer to add it to the test suite instead.
6. For a cross-cutting change, ask other models to break it with the `bridge-room` skill in review mode. Give them the changed invariant, the neighbouring systems that touch the same state, and the step-2 safety fact as a claim to disprove, not to confirm. Merge the risks that check out into your writeup. If bridge-room is unavailable, say so in the writeup and continue.

## Findings: good and bad

**Good — real breakage beyond the diff, with a concrete failure path:**
- **Global filter breaks an untouched background job:** Adding a soft-delete query filter hides deleted rows from an orphan-media sweeper. Assets older than 24h look unreferenced and get deleted from storage during the 7-day restoration window, breaking restore even though every test in the diff passes.
- **External async flow outlives a local guard:** Starting a Stripe Checkout records nothing that blocks entity deletion. An owner deletes the entity, then finishes paying in the open tab; the webhook's filtered `SingleAsync` throws 500 on every retry, billing a deleted entity with no UI left to cancel.
- **Wrong cross-feature state assumption:** Restore checks `IsActive`, missing that scheduled account deletion leaves `IsActive = true` while a deletion timestamp is set. Restoring re-attaches a visible entity, so the 30-day erasure job skips that owner indefinitely.
- **Client cache or stale-dialog race:** Navigating before removing a deleted item from cached lists leaves it clickable during a slow refetch; returning a name-mismatch error without refreshing the entity traps the user in the confirmation dialog after a concurrent rename.

**Bad — noise to cut, verify away, or downgrade to follow-ups:**
- **Vague warnings without a path:** "Global query filters might affect other queries" with no named caller, `file:line`, or reachable failure sequence.
- **Diff-only reassurance:** Stopping once auth, row locks, migration, and unit tests in the diff look clean, without checking background jobs, webhooks, or sibling handlers.
- **Scope creep as blockers:** Treating pre-existing or product-policy tradeoffs (previously issued signed URLs staying valid until expiry, unique-key reuse policy) as merge blockers instead of out-of-scope follow-ups.
- **Nits weighted like bugs:** Mixing minor copy tweaks, helper duplication, or low-impact edge cases (e.g. `U+FEFF` trimming differences between JS and .NET) in with data loss or billing breakage.
- **Unchecked claims:** Repeating another model's finding, especially one only a single model raised, without opening the cited `file:line` and confirming the failure actually happens.

## What to hand back

Keep it short: a writeup that needs scrolling is the convincing-but-unproven kind this skill exists to avoid.

- **What it does.** What changed, including the part that isn't obvious.
- **The one fact it's safe because of.** State it, say which level you got it to, and show the proof. If you couldn't prove it, write unproven.
- **Risks.** Each names how it breaks, the `file:line`, how likely and how bad, the level you got it to, and how to check. Paste the proof for the ones that matter.
- **Cleared.** What you checked and why it's fine.
- **Before you merge.** The cheapest test or repro that catches the real bug.

Cite real code, and strip anything private before the writeup goes anywhere public.

**Reply:** the writeup above, with the one safety fact either proven or marked unproven.
