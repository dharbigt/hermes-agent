# Local Features in hermes-agent-work

This document catalogs discrete features added to `/opt/data/hermes-agent-work`, our custom branch of the official Hermes Agent project.

## Messaging & Connectivity

- **Keybase Plugin Integration** (`feat(plugin): adding keybase`)
  - Full Keybase adapter for Hermes gateway messaging
  - Per-profile session ownership + multiplex-aware locking
  - Per-profile `state.db` mirroring with migration from legacy rows
  - Session reset teardown handling (`/reset` support)
  - Graceful buffer clearing + session greeting on agent reset
  - Multi-profile safe platform routing and runtime status persistence
  - README documentation in `plugins/keybase/README.md`

## Agent Session Control

- **Agent-Callable reset_session Tool** (`feat: agent-callable reset_session tool (gated, reuses /reset teardown)`)
  - Agent can trigger session reset via a configurable tool (not just `/reset` slash command)
  - Extracted shared `_reset_session_by_key()` session teardown logic (single source of truth)
  - Full teardown includes: generation invalidation, agent slot release, resource cleanup, conversation scope clear, delegation interruption, session ID rotation, lifecycle hooks
  - Gated by `agent.allow_agent_session_reset: false` config flag (off by default, opt-in)
  - New 'session' toolset; wired into `hermes-gateway` when flag is enabled
  - Check function gates tool availability
  - Comprehensive test coverage in `tests/tools/test_reset_session_tool.py`
  - Handler resolves gateway runner via `_gateway_runner_ref()` and session key via context

## Development & Repository Tools

- **Git Toolset** (`feat(tools): add opt-in profile-gated git toolset`)
  - Five git operations: `git_status`, `git_diff`, `git_commit`, `git_push`, `git_create_pr`
  - All operations confined to configured `workspace_root` and `allowed_repositories`
  - Non-interactive execution (no prompts, fully automated)
  - Disabled by default; separate config gates for commit, push, and PR creation
  - Profile-scoped (each profile can enable/disable independently)
  - Comprehensive test suite in `tests/tools/test_git_tools.py`
  - Used with Keybase profile for automated repository workflows
  - Includes PR creation with title, body, and target branch support

## Language Learning & Practice

- **Duolingo Learning Data Plugin** (`feat(plugin): add Duolingo learning data tools`)
  - Plugin: `plugins/duolingo/` with client, tools, and tests
  - Integrated Duolingo API client for learning data access
  - 166+ lines of learning-data extraction tools
  - Full test suite with 76+ test cases
  - README documentation at `plugins/duolingo/README.md`

- **Duolingo Practice Hub Integration** (`feat(duolingo): switch review queue to Practice Hub learned-lexemes`)
  - Switched review queue system to use Practice Hub learned lexemes
  - Better alignment with Duolingo's official learning workflow

- **Duolingo Practice Brief & Text Coverage Tools** (`feat(duolingo): add practice brief and text coverage tools`)
  - New tools for generating practice briefs from learned vocabulary
  - Text coverage analysis to measure vocabulary presence in supplied text
  - Supports both lexeme lists and Practice Hub-sourced data

## Fixes & Improvements

- **Multiplex-Safe Platform Routing for Keybase**
  - Restored `kind:platform` enum classification under multiplex mode
  - Per-profile runtime status persistence
  - Proper routing when running multi-profile gateway

- **Multiplex Profile Resolution**
  - Reset session gate resolves profile from session key when contextvar unset
  - Double-nested profile config path handling under multiplex
  - Agent transcript writing to profile-scoped `state.db` (not shared)

- **Registry & Caching**
  - Fixed `_CHECK_FN_TTL_SECONDS` constant usage in `_check_fn_cached`
  - Correct cache function TTL application across plugin check functions

- **Test Infrastructure**
  - Removed committed pytest temp directory (`.pytest_tmp_*`) from git tracking
  - Added `.gitignore` rule for pytest temporary artifacts

## Merge Status

- **Latest merge commit:** `830badf6dc` — "Merge upstream/main into work branch" (Nov 4, 2026)
- **Upstream reference:** `71736c9f32` — "docs(bot-mode): canonical-groups doc describes the roster rows, not the Refresh button"
- **All upstream changes through:** November 2026 (latest official main)
- **Conflicts resolved:** 9 files with strategic merges:
  - Kept our Keybase plugin hooks and `/clear` command support
  - Kept our agent-callable `reset_session` tool and configuration gates
  - Kept our Git toolset for profile-scoped repository operations
  - Preserved all custom features while integrating latest upstream
- **Feature isolation:** Each feature is independently reviewable via its commit(s)
