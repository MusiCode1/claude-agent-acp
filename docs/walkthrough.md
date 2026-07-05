# Walkthrough — drive-coding fork of `@agentclientprotocol/claude-agent-acp`

> Fork owned by `MusiCode1/claude-agent-acp`. Branch `drive-coding` tracks upstream
> releases; drive-coding consumes it as a `github:` dependency (build-on-install via
> `prepare`). This log records what was actually done per commit — not architectural
> rationale (that lives in drive-coding's `docs/decisions/drive-coding.md`, brief:
> `docs/plans/slice-claude-subagent-adapter-fork.md`).

## Commit 0 — sync to v0.55.0 + `prepare` script

- Branch `drive-coding` created from upstream tag `v0.55.0` (not from the old `main`,
  which was ~0.48 and 7 releases behind).
- `npm install` + baseline `npm run build && npm test`.
  - `build`: clean (tsc exit 0).
  - `test`: 470 passed / 2 failed / 19 skipped (491 total). The 2 failures
    (`toolInfoFromToolUse` title relativization, `toDisplayPath`) are **pre-existing,
    Windows-only path-separator noise** — `toDisplayPath` uses `path.relative` which
    returns `\` on Windows vs the POSIX-authored test expectation of `/`. Unrelated to
    this slice's scope (task_* passthrough / subagent prose) and not touched by either
    commit. Left as-is per brief (no scope creep) — documented here for the record.
- Added `"prepare": "npm run build"` to `package.json` scripts (template from
  `MusiCode1/codex-acp#drive-coding`) so the `github:` dependency ships a `dist/` on
  install.

## Commit 1 — task_* passthrough

- `src/acp-agent.ts`: split the shared `break` between `task_started` /
  `task_progress` / `task_notification` / `task_updated` and their 4 neighbors
  (`hook_started`/`hook_progress`/`hook_response`/`files_persisted`, which keep their
  own untouched `break`). The four `task_*` cases now emit a `tool_call_update`
  `session/update` carrying the raw SDK frame verbatim under
  `_meta.claudeCode.task`, with `toolCallId` = `tool_use_id` (falls back to
  `task_id` for `task_updated`, which doesn't carry a `tool_use_id`).
- No mapping/normalization — lossless passthrough per the brief's "no dropping"
  principle.
- Test: `src/tests/acp-agent.test.ts` — new suite streams all 4 `task_*` subtypes
  and asserts `client.sessionUpdate` was called with matching `toolCallId` and
  `update._meta.claudeCode.task` equal to the mock frame. Regression: existing
  `hook_*`/`files_persisted` behavior untouched (full suite green minus the 2
  pre-existing Windows failures).

## Commit 2 — subagent prose passthrough

- `src/acp-agent.ts` ~2315: removed the `else if (message.type === "assistant")`
  branch that filtered out `text`/`thinking` content items for subagent messages
  (`parent_tool_use_id !== null`). Content now falls through to the general
  `else { content = message.message.content }` path — nothing dropped.
- Did not touch `parentToolUseId: message.parent_tool_use_id` (already wired into
  `toAcpNotifications`, which tags every chunk's `_meta.claudeCode.parentToolUseId`)
  — that's what prevents subagent prose from being mistaken for top-level content.
  Did not touch any of the `parent_tool_use_id === null` gates on the top-level
  stream.
- Test: streamed an `assistant` message with `parent_tool_use_id: "toolu_X"` and
  `[text, thinking]` content; asserted both chunks are emitted (not dropped) and
  each carries `update._meta.claudeCode.parentToolUseId === "toolu_X"`. Added a
  regression case: `parent_tool_use_id: null` (top-level) does **not** get a
  `parentToolUseId` in `_meta` — confirms no leak/mistagging on the main feed.
- **Deviation (documented, not escalated):** one pre-existing test — "does not leak
  subagent assistant text into the top-level feed" — pinned the exact old filter
  behavior this commit removes (its own comment: "must stay filtered out, not
  surface as a fallback chunk", scoped to `parent_tool_use_id: "tool_use_1"`, i.e.
  subagent content, not the top-level stream). This is not the §7 escalation
  trigger ("removing the filter breaks a test — sign the top-level depends on it")
  — it's an obsolete test asserting the behavior Commit 2 is explicitly designed to
  reverse. Updated it in place to assert the new lossless-passthrough contract
  (content forwarded + tagged with `parentToolUseId`), consistent with the new
  "subagent prose passthrough" suite added alongside it. No other test in the 202
  in `acp-agent.test.ts` broke — confirms this was an isolated, expected update,
  not a hidden top-level coupling.

## Status

All 3 commits done and pushed to `origin/drive-coding`.

- `npm run build`: clean (tsc exit 0) after every commit.
- `npm test` (full suite, all files): **475 passed / 2 failed / 19 skipped (496
  total)**. The 2 failures are the same pre-existing Windows path-separator noise
  from the Commit 0 baseline (470→475: +5 net new tests — 3 for task_* passthrough,
  2 for subagent prose passthrough; one pre-existing test updated in place, not
  counted as new).
- `npm run lint` (eslint): clean.
- `npm run format:check` (prettier): **fails on this Windows checkout for every
  file in the repo, including ones untouched by this slice** — confirmed to be a
  pure CRLF/LF artifact of `core.autocrlf=true` on Windows (`npx prettier --check
  --end-of-line auto .` passes 0 issues). Not a real formatting problem and not in
  scope for this slice (pre-existing, environment-level, affects the whole repo
  uniformly). The two source files this slice touched are prettier-clean under
  `--end-of-line auto`.
