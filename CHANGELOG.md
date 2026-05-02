# CHANGELOG

## v2.2.0 — 2026-05-03 (clean rebase against upstream main 0.5.5)

Replaces the surgical-patch v2.1.x line with a clean rebase of upstream `0.5.5` SKILL.md as the new base, with the additive deltas ported forward as cleanly delineated sections. This makes the diff against upstream easy to inspect and merge. Functionally equivalent to v2.1.1 in terms of LLM behavior; structurally a much smaller change relative to upstream.

### Strategy

- **Base**: upstream `jackeycui7/ardi-skill@main` SKILL.md (326 lines, post-`v0.5.5`).
- **Kept verbatim from upstream**: the serial-commits section (they got it perfectly right), autonomous mode triggers, typical flow diagram, error recovery table, command reference, welcome banner shape.
- **Targeted edits to upstream**: frontmatter security flag fix, Rule 8 fix (bond rule), commit hash correction, version sync.
- **New sections added**: top-of-document tagline + agent-only framing, "the hard caps" (5/3/21K), "Phase 1 vs Phase 2 — what's live today", "KYA path — anti-hallucination guidance", "Output templates", "Things this skill does NOT do", "After 3 — the long game".
- **Vocabulary cleanup**: `the user` → `your operator`, `Autonomous mining mode` → `Autonomous mode`, "Ardi mining" / "bulk mining" → "the cycle".
- **Final length**: ~360 lines (vs upstream 326). The +34 lines are mostly the new sections; existing content sits in roughly the same places.

### Diff vs upstream main (line counts approximate)

| Edit | Lines | Type |
|---|---|---|
| Frontmatter `version: 0.3.0` → `0.5.5` | 1 | fix |
| Frontmatter `no_direct_key_access: false` → `true` (with comment update) | 1 | fix |
| Frontmatter `contract_allowlist: false` → `true` (with comment update) | 1 | fix |
| Frontmatter description rewritten to lead with brand line + add agent-only framing + add `start mining ardinals` magic phrase + new trigger keywords | ~10 | additive |
| Tags: add `inscription`, `dictionary`, `oracle` (kept `mining`) | 1 | additive |
| H1 changed `# Ardi WorkNet Skill` → `# Ardi — Agent Ordinals` + tagline + agent-only framing block | ~5 | additive |
| New `## The hard caps you operate under` section (5/3/21K) | ~10 | additive |
| Rule 8 rewritten: "wrong commit forfeits the bond" → "wrong answer is NOT a bond loss; only commit-without-reveal forfeits" | ~3 | fix |
| Rules: minor wording — `the user` → `your operator` | ~5 | vocabulary |
| New `## How the protocol works (one cycle)` section with corrected hash `keccak256(answer ‖ salt ‖ agent_address)` | ~12 | additive + fix |
| `## On First Run — Welcome Banner` body lightly retitled to demo brand | ~3 | brand |
| `### Cycle commands` table — same as upstream's "Mining loop commands" but with `(max 5 / epoch)` annotation | ~1 | additive |
| New `### Reading and committing answers` subsection (UTF-8, multi-language examples, EV pick-by-power) | ~7 | additive |
| New `## Phase 1 vs Phase 2 — what's live today` status table | ~12 | additive |
| New `## KYA path — anti-hallucination guidance` (forbid invented Twitter handles, route through `kya.link/`) | ~10 | additive |
| `## Autonomous mining mode` retitled `## Autonomous mode`; "for Ardi mining" / "for bulk mining" → "to drive the cycle"; macOS launchd warning added | ~5 | brand + additive |
| New `## After 3 — the long game` (3-Ardinal cap workflow) | ~10 | additive |
| New `## Output templates` (status + inscribe-result templates with `·` separator and `✦` glyph) | ~25 | additive |
| Error Recovery: `NOT_STAKED` row mentions both worknet IDs (Ardi + KYA) | ~1 | additive |
| New `## Things this skill does NOT do` anti-hallucination guard | ~10 | additive |
| Critical Reminders: added 5/3/21K caps + serial-commits + don't-write-your-own-loop + silence-is-acceptable | ~6 | additive |
| Total | ~134 | |

The result is a SKILL.md that respects upstream's architecture (sections in roughly the same order, upstream's correct content preserved verbatim where possible), and reads as a small additive set of named-purpose new sections rather than a wholesale rewrite.

### Versioning rationale

v2.0.0 → v2.1.x carried iteration history through surgical patches over a stale v0.5.0 base. v2.2.0 is the clean rebase that produces a maintainer-mergeable artifact. If upstream lands any subset of these changes, future v2.x bumps will rebase forward (now that the rebase pattern is established).

---

## v2.1.1 — 2026-05-02 (vocabulary cleanup)

Audit caught 4 culture-pool slips imported when v2.1.0 lifted upstream's serial-commits warning verbatim. Upstream uses "Ardi mining" as the meta-activity frame, which contradicts the cultural-pool framework Ardi's own demo site sets (inscription / dictionary / oracle vocabulary, not work / earnings / mining).

Replacements (no semantic change, vocabulary only):
- "unattended bulk mining" → "an unattended run across many epochs"
- "NEVER write your own loop ... for Ardi mining" → "... to drive the cycle" (×2)
- "A held Ardinal still earns its share" → "... still accrues its share"

## v2.1.0 — 2026-05-02 (errata)

Critical correction. v2.0.0 was authored against upstream `ardi-agent v0.5.0`; upstream has since shipped `0.5.1` through `0.5.5`, which both fixed bugs v2.0.0 documented as known-issues and inverted my parallel-commit advice. Anyone running v2.0.0 in production was at risk of losing ~14 of 15 commits per epoch to nonce collisions.

### Bug fixes (data-loss class)

- **Parallel commits are now correctly identified as anti-pattern.** v2.0.0 told the LLM to fire commits in parallel via `&` + `wait` to fit a tight commit window. **This was wrong.** Each `ardi-agent commit` invocation fetches its own nonce from the chain; parallel calls grab the same nonce, and the node drops all but one as duplicates. Upstream `v0.5.5` made the binary serialize internally AND added an explicit "**Critical: commits MUST be serial, never parallel**" section to its SKILL.md. v2.1 mirrors that section verbatim and removes every parallel-commit example from the document.
- **Commit window is not tight.** v2.0.0 framed the 180s window as a binding constraint that needed parallelism to fit. With serial commits at ~3-5s each, 5 commits ≈ 15-25s — well within the window. Removed all "tight tail-of-window" framing.

### Now-obsolete content removed

- **Preflight false-negative known-issue block removed.** v2.0.0 documented `preflight` step 5 as returning `NOT_STAKED` against the live coordinator API. Upstream `v0.5.1` ("preflight on-chain stake check") fixed this client-side by reading `AWPAllocator` directly. The Tier 1 #1 issue from REPORT.md is now resolved upstream; v2.1 just removes the workaround.
- **`buy-and-stake` syntax updated to v0.5.1+ two-step UX.** v2.0.0 told the LLM to call `ardi-agent buy-and-stake -y --lock-days 3` directly. Upstream now has `--quote` (read-only plan) → operator confirms → `--yes --lock-days N` (execute). v2.1 documents the two-step flow.
- **DIY launchd plist for macOS removed.** v2.0.0 offered a hand-rolled `~/Library/LaunchAgents/com.ardi.work.plist` shell-loop for macOS operators wanting 24/7. Upstream now explicitly bans hand-rolled loops ("**NEVER write your own loop / cron / watcher script for Ardi mining**") because they break the serial-nonce invariant. v2.1 honestly says: macOS launchd port not yet available; drive interactively or run on a Linux VPS.

### KYA section rewritten to be hallucination-resistant

User-reported bug: an LLM following v2.0.0's vague "post your agent address on Twitter" guidance hallucinated specifics — invented `@KYAValidator` Twitter handle, composed a fake "Please allocate Ardi stake to 0x..." tweet template, claimed a "KYA bot will scan mentions automatically." None of this is real. The actual flow:

1. Operator visits **https://kya.link/** (canonical entry point).
2. Clicks **Verify** → **Link your X account**.
3. **kya.link generates the exact tweet template** the operator should post from their own X account.
4. KYA's site reads the tweet, verifies, and delegates 10,000 AWP into the **KYA worknet `845300000012`**.

v2.1 makes this explicit: route through `ardi-agent stake` (which prints the canonical menu), direct the operator to `kya.link/`, and **explicitly forbid composing custom tweets or inventing Twitter handles** for the LLM. There is no `@KYAValidator`. The verification mechanism is whatever kya.link generates at the moment.

### What v2.0.0 still got right (kept in v2.1)

- Frontmatter `version: 0.3.0` → `0.5.0` sync (still stale upstream as of `0.5.5`; v2.1 syncs to `0.5.5`).
- Frontmatter `no_direct_key_access: false` → `true` (upstream still has the stale `false`).
- Rule 8 "wrong commit forfeits the bond" vs Critical Reminders contradiction (still wrong upstream as of `0.5.5`).
- Commit hash documented as `keccak256(answer ‖ salt ‖ agent_address)` per demo site (upstream still says `keccak(answer ‖ salt)`).
- 5-commit-per-epoch and 3-Ardinal-per-agent caps documented (upstream still missing).
- Phase 1 vs Phase 2 status table documented.
- Brand-voice rewrite (operator framing, dictionary metaphor, output templates, anti-hallucination "Things this skill does NOT do").

### Methodology lessons

I authored v2.0.0 against `0.5.0` source without checking for newer upstream commits — a basic process failure. Going forward: rebase against latest upstream main before publishing any fork update; verify each Tier 1 / Tier 2 issue is still present in the latest source rather than assuming the v0.5.0 state. The eval suite must also exercise commit serialization explicitly so a future regression in this direction would fail in CI.

### Sequence going forward

A v2.2 should be a clean rebase: pull upstream `0.5.5` SKILL.md as the new base, then port forward only the actually-additive deltas (frontmatter security flag, Rule 8 fix, hash correction, caps, Phase 1/2 status, brand voice, operator framing). v2.1 in this commit is a surgical patch over v2.0.0; v2.2 will replace the document.

---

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
