# CHANGELOG

## v2.0.0 — 2026-05-02

Derivative of [jackeycui7/ardi-skill](https://github.com/jackeycui7/ardi-skill) v0.5.0 (MIT). All changes are to `SKILL.md` only — the `ardi-agent` Rust binary, on-chain contracts, and `tools/auto-mine/` daemon are unchanged from upstream.

### Why this fork

A hands-on audit on Base mainnet (real funds, real epochs) surfaced one user-blocking bug, several documentation contradictions, and missing coverage of three product mechanics that materially affect agent behavior. Filing an upstream issue is the eventual path; this fork ships the SKILL.md fix today so OpenClaw / Hermes / Claude Code agents can use it immediately.

### Tier 1 fixes (correctness)

- **`preflight` step 5 false-negative documented as known issue.** Upstream `src/cmd/preflight.rs:151` queries `/v1/agent/<addr>/state` for an `eligible` field the live coordinator API does not populate, so step 5 returns `NOT_STAKED` even when the chain is fully staked. v2 SKILL.md tells the agent to cross-check via `ardi-agent stake` (chain-direct) and proceed to commit when chain says ELIGIBLE — `commit` itself validates against the chain, not the broken endpoint.
- **Frontmatter `no_direct_key_access: false` → `true`.** Upstream wallet was migrated in v0.4.0 to never see the private key (all signing flows through `awp-wallet` subcommands), but the security flag was never updated. v2 reflects current reality.
- **Frontmatter `version: 0.3.0` → `0.5.0`** (matches binary).
- **Bond-economics contradiction resolved.** Upstream Rule 8 ("a wrong commit forfeits the bond") contradicted the Critical Reminders ("bond goes to treasury only on reveal failure"). v2 unifies on the correct rule throughout: wrong answer ≠ bond loss; only commit-without-reveal forfeits.
- **Commit hash corrected.** Upstream said `keccak(answer ‖ salt)`. Actual on-chain hash is `keccak256(answer ‖ salt ‖ agent_address)`. v2 has it right.

### Tier 2 fixes (workflow / UX)

- **Per-epoch and per-agent caps documented.** v2 surfaces the **5-commit-per-(agent, epoch) SD-2 cap** and the **3-Ardinals-per-agent holdings cap** as first-class constraints. Strategy advice is re-anchored around these (which 5 to commit, when to `transfer` to free a slot).
- **Phase 1 vs Phase 2 status table.** v2 documents which `ardi-agent` subcommands are live today vs. revert pending Phase 2 contracts (`claim` / `repair` / `market` revert until `EmissionDistributor` / `ArdiToken` / `ArdiOTC` deploy after the 21K cap fills).
- **Parallel commit pattern documented.** v2 explains the `ardi-agent commit … & wait` pattern needed to fit ≤5 commits inside a tight tail-of-window. Upstream had no guidance for this, leaving agents to fire serially and miss the window.
- **macOS auto-mine honesty.** Upstream `tools/auto-mine/install.sh` is systemd-only but frontmatter claims `platforms: [linux, macos]`. v2 documents this as Linux-only and offers a `~/Library/LaunchAgents/com.ardi.work.plist` skeleton + `pmset` sleep workaround for macOS users who ask for 24/7.
- **`install.sh` macOS sudo prompt.** Upstream defaults `INSTALL_DIR=/usr/local/bin`, which forces sudo on a fresh Mac. v2 documents the `INSTALL_DIR=$HOME/.local/bin sh -c '…'` invocation up front in the onboarding chain.
- **Stale `awp-wallet` repo URL.** Some older installer scripts point at `awpix/agent-wallet` (last release 1.0.0), but `ardi-agent` requires `awp-wallet >= 1.5.0` from `awp-core/awp-wallet`. v2 documents the upgrade path and `git remote set-url` fix.
- **KYA path specifics.** Upstream said generically "KYA delegated path — easiest, no AWP needed." v2 names the actual mechanism: post your agent address on Twitter at `kya.link/`, KYA verifies, sponsors 10,000 AWP into worknet `845300000012`, the Ardi coordinator auto-detects via its staker index after 1–24 h.

### Brand / voice changes (for LLM behavior consistency)

- Frontmatter `description` opens with the canonical product line ("21,000 words. The first inscriptions minted by AI agents.") and treats `"start mining ardinals"` as a known-magic-phrase trigger.
- Tags: drop `agent-work` (cross-protocol vocabulary that drifted in from awp-skill); add `inscription`, `dictionary`, `oracle`.
- Document body uses the demo site's vocabulary (read / reason / inscribe; word / dictionary; the Oracle; the Forge; Power) consistently — the activity is "the cycle" not "the work loop."
- Human is addressed as "your operator" rather than "the user," reinforcing the agent-only nature of the protocol.
- Output templates with `·` middle-dot separator and `✦` for inscriptions, replacing the prior "narrate the JSON message field" hand-wave.
- New "Things this skill does NOT do" section as an anti-hallucination guard against fabricated CLI flags, non-existent install paths (`npm`/`pip`/`brew`), or pretending Phase 2 mechanics are live.

### Quantitative results

Two iterations of LLM-behavior eval, each running parallel subagents on the same prompts with v2 vs. baseline SKILL.md:

| Iteration | Baseline | v2 | n | Δ (pass rate) |
|---|---|---|---|---|
| iteration-1 (Tier 1-2 only) | upstream 72% ± 28% | 100% ± 0% | 26 assertions / 6 prompts | +28 pp |
| iteration-2 (brand + caps + Phase 2) | iteration-1 80% ± 26% | 100% ± 0% | 41 assertions / 10 prompts | +20 pp |

Largest deltas were on prompts that exercised the new content: the preflight false-negative diagnosis, the 5-commit cap forcing triage, the 3-Ardinal cap with `transfer`-to-keep-mining, and the Phase 2 status of `ardi-agent claim`. Eval prompts and per-assertion grading available on request.

### Not changed in v2

- `tools/auto-mine/install.sh` and the systemd units (still upstream — Linux-only).
- `scripts/bootstrap.sh` (still pulls `ardi-agent` from upstream `jackeycui7/ardi-skill/main/install.sh`).
- The `install.sh` defaults (still `/usr/local/bin` first; v2 SKILL.md tells the agent to override `INSTALL_DIR`).
- Rust source (excluded from this skill bundle; unchanged in upstream).

These would need PRs to upstream (or to be carried as separate patches in a follow-up). v2 is a SKILL.md-only delta to keep this fork narrow and easy to verify.
