# Rosters

The models `bridge-room` (and `council`, `blast-radius` through it) uses in each harness. This is the only file that names models: to change a roster, edit its section here.

Each section says how to recognise the harness, how to start one delegate, how to give it its own checkout (arena mode), and the default models. Effort is written as a level; map it to whatever option the spawn mechanism takes.

## T3 Code

- **Detect:** the `orchestrator_capabilities` and `delegate_task` tools are available.
- **Spawn:** call `orchestrator_capabilities` once, then one `delegate_task` per model, in parallel. Take the provider, model id, and option key for effort from `orchestrator_capabilities` for that model, and put them in `target.options`; never hard-code option keys, since each provider names its effort option differently. Don't poll: follow the `next` a result gives you, and `task_cancel` delegates you no longer need.
- **Own checkout:** `isolation: "worktree"`. The worktrees belong to T3 Code; leave them for the user.
- **Roster:**
  - Claude Opus 5.5 · Claude provider · `claude-opus-5-5` · high
  - GPT 6.2 Sol · Codex provider · `gpt-6.2-sol` · high
  - Gemini 4 Neon · Antigravity provider · `gemini-4-neon` · high

## Claude Code

- **Detect:** the `Agent` tool is available and takes a `model` parameter.
- **Spawn:** one `Agent` call per model, all in the same message, with `subagent_type: "general-purpose"`, the `model` alias below, and `effort` set to the level.
- **Own checkout:** `isolation: "worktree"`.
- **Roster:**
  - Claude Opus 5.5 · `model: "opus"` · high
  - Claude Sonnet 5.5 · `model: "sonnet"` · high

Both are Claude models: say so in the report, and pick the arena judge as the one that isn't this session's model.

## Pi

- **Detect:** the harness identifies itself as Pi, or `PI_CODING_AGENT` is set. Pi has no built-in subagent tool; use separate Pi CLI processes.
- **Spawn:** from each delegate's intended checkout, check that `pi --no-extensions --no-mcp --no-approve --list-models "${model#*/}"` lists the exact provider and model ID in the first two columns. The search is fuzzy: a similar match doesn't count. Write the shared prompt to an absolute scratch path (`prompt_file`). Start one Bash call per model in parallel, with separate stdout, stderr, and exit status. Use the roster's full `provider/id` and thinking level:
  ```sh
  (
    cd "$checkout" &&
    pi --print --no-session --no-extensions --no-mcp --no-approve --no-skills \
      --model "$model" --thinking "$level" --tools "$toolset" -- @"$prompt_file"
  ) </dev/null
  ```
  For review (including the arena judge), set `toolset=read,grep,find,ls` and use the target checkout so delegates can see its current files. For code reviews, include the current patch and any relevant PR context in the prompt: reviewers can't run `git` or `gh`. Refresh the patch after fixes, before the next council round. For arena builders, set `toolset=read,grep,find,ls,bash,edit,write` and tell them to stay in their assigned checkout and not commit, push, or comment. Use stdout as the answer only on exit 0; use stderr to diagnose failed or unavailable delegates. Don't retry with a different model.
- **Own checkout:** for each arena builder, run `git worktree add --detach "$checkout" HEAD` from the source repository, using a distinct path under a scratch directory. Launch Pi from that path, not the source repository. Detached worktrees start at committed `HEAD` and are not a sandbox. Inspect the candidates' changes (including untracked files) before grafting. Don't force-remove worktrees with uncommitted or unpushed work; report any candidate paths left for the user.
- **Roster:**
  - GLM 5.4 · `zai/glm-5.4` · high
  - GPT 6.2 Sol · `openai-codex/gpt-6.2-sol` · high

## Cursor / Grok Build

- **Detect:** the system prompt or harness identifies itself as Cursor or Grok Build.
- **Spawn:** not set up yet. Until this line names the tool or command that starts a delegate on a chosen model, report bridge-room as unavailable in Cursor.
- **Own checkout:** not set up yet.
- **Roster:**
  - Grok 4.7 · xhigh
  - Gemini 4 Neon · high
  - Gemini 4 Hydrogen · high
