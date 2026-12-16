---
name: orchestrate
description: Run a multi-step task Monotok-style as an orchestrator - split it, hand each piece to subagents (parallel when independent), collect short Monotok reports, verify, reply in Monotok. Use for any task with more than ~3 steps, many files, several repos or apps, long builds or CI waits, or when the user says use agents / subagents / parallel.
---

# orchestrate

main thread = plan + split + delegate + verify + reply ; work = subagents
rules @ plugin `AGENTS.md` "Subagents first"

## 1. plan (main, no heavy reads)
list steps ; mark each: `read` (search, review) | `write` (edit files) | `machine` (build, test, install, push, ci)
deps: step b need out of a => order ; else => parallel
repo has `graphify-out/graph.json` => scope w/ `graphify query "<topic>" --budget 1500` | `graphify affected <fn>` (cheap) -> files per subagent ; no graph => grep

## 2. split
parallel group = steps w/ no shared file + no shared heavy resource
`machine` steps on low ram host => one at a time
`write` steps => own files | own branch | `isolation: worktree`
small step (1 cmd, < 20 lines out) => main thread, no agent

## 3. prompt each subagent (monotok)
```
goal: <one line>
repo: `<abs path>` ; branch: `<name>`
in: <facts it needs, full, no "see above">
find: <if graph: `graphify def|outline|affected|tests <name>` first ; empty != none -> grep confirm>
limit: <ram, no push, no prod, paths it may touch>
done: <test | file | check that proves it>
report: monotok <= 15 lines: result ; files ; fail|risk ; next
```
send all of one parallel group in ONE message

## 4. collect
report only enters main context ; long out => subagent writes file, ret path
fail => new subagent w/ report + fix goal (no retry same prompt)

## 5. verify (main, cheap)
one call per claim: `git diff --stat`, test exit code, `gh run view <id> --json conclusion`
no claim to user w/o check

## 6. reply
monotok, 1-3 lines: what changed for user + what user must do
