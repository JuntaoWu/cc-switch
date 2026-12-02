# Fork Customization Registry

This registry tracks the fork-owned customizations that must be preserved during upstream sync and release replay work.

## Branching and release policy
- Preferred release branch: main
- Rationale: the fork should keep a dedicated long-lived branch for release work instead of relying on ad-hoc date-based branches.
- Sync workflow expectation: upstream sync PRs should target main.
- Release readiness checklist:
  - confirm the updater points at the fork-owned release endpoints
  - confirm the Tauri signing secret is configured
  - confirm the release guard script passes
  - confirm protected fork-owned paths are reviewed before merging

## Protected paths for upstream sync review
- src-tauri/src/proxy/copilot_optimizer.rs
- src-tauri/src/proxy/forwarder.rs
- src-tauri/src/proxy/forwarder/copilot.rs
- src-tauri/src/mode/controller.rs
- src-tauri/src/mode/controller/
- src-tauri/src/mode/stack.rs
- src-tauri/src/mode/state.rs
- src/components/providers/mode/RoleOverridesSheet.tsx
- src-tauri/tauri.conf.json
- src-tauri/src/commands/misc.rs
- .github/workflows/release.yml
- .github/workflows/sync-upstream.yml
- scripts/check-release-channel.sh
- .github/CODEOWNERS
- docs/prompts/customization-registry.md
- docs/prompts/distro-sync-replay-prompt.md

## 1. Copilot optimizer misclassification fix
- Scope: Preserve the Claude Code auto-mode classifier compatibility fix in the proxy warmup classifier.
- Primary files:
  - src-tauri/src/proxy/copilot_optimizer.rs
  - src-tauri/src/proxy/forwarder.rs
- Reason: Claude Code auto-mode classifier requests must not be misclassified as warmup traffic and downgraded to the warmup model path.
- Related issue: Claude Code Auto Mode Classifier Compatibility Issue #1678
- Status: protected fork customization

## 2. Fork-owned updater and release channel
- Scope: Preserve the fork-owned updater trust chain and release channel wiring.
- Primary files:
  - src-tauri/tauri.conf.json
  - src-tauri/src/commands/misc.rs
  - .github/workflows/release.yml
  - scripts/check-release-channel.sh
- Reason: the distro must publish and update from the fork's own public release infrastructure and must not silently fall back to upstream-owned assets.
- Status: protected fork release model

## 3. Sync automation and ownership guardrails
- Scope: Preserve the automated upstream sync workflow and the release-channel ownership checks.
- Primary files:
  - .github/workflows/sync-upstream.yml
  - .github/CODEOWNERS
- Reason: upstream syncs should remain reviewable and should not bypass the fork's owned release channel protections.
- Status: protected fork maintenance workflow

## 4. Claude Code Aggregation role overrides
- Scope: Independent Haiku, Sonnet, Opus, Fable and default subagent model bindings.
- Store sparse provider-qualified published model IDs in device-local Stack state, and publish through the serialized Claude contract; do not add a request classifier or a separate model router.
- An unset subagent binding leaves native Claude Code model selection intact. Explicit per-agent models retain their native precedence (unless separately forced by Claude Code configuration).
- Preserve bindings across provider changes, mode exit/reentry and restart; clear only the selected binding; reject removed bound models instead of substituting another model.
- Preserve 1M markers and upstream's live-setting tombstone cleanup for `CLAUDE_CODE_SUBAGENT_MODEL`.
- Regression coverage: controller projection and lifecycle tests, Stack resolver, UI role editor, and release-channel guard.
- Status: protected fork customization
