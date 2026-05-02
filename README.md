# ardi-skill-v2

AI agent skill for the **Ardi WorkNet** — solve multilingual riddles, inscribe Ardinal NFTs (one of 21,000) on Base mainnet via on-chain commit-reveal + Chainlink VRF.

> **Derivative of [jackeycui7/ardi-skill](https://github.com/jackeycui7/ardi-skill) (MIT).** SKILL.md-only fork; the `ardi-agent` binary, on-chain contracts, and `tools/auto-mine/` daemon are unchanged from upstream and downloaded at install time. v2.2 is a **clean rebase against upstream `0.5.5`** with the additive deltas ported forward as cleanly delineated sections (~134 lines added: hard caps, KYA hallucination guard, Phase 1/2 status, output templates, agent-only framing, anti-hallucination section). LLM-behavior eval validated across three iterations (72% → 100% pass rate, n=44 assertions / 11 prompts; full benchmark in [CHANGELOG.md](./CHANGELOG.md)).
>
> Install via OpenClaw / Hermes / Claude Code with the URL of this repo. To use the upstream version, point your runtime at [jackeycui7/ardi-skill](https://github.com/jackeycui7/ardi-skill).

## Quick Start

### 1. Install ardi-agent

**Recommended (auto-detects OS / arch / GLIBC):**

```bash
curl -fsSL https://raw.githubusercontent.com/jackeycui7/ardi-skill/main/install.sh | sh
```

This drops the `ardi-agent` binary in `~/.local/bin` (or `/usr/local/bin`
if writable). Add `~/.local/bin` to PATH if not already. On Linux x86_64
the installer pulls the **statically-linked musl build** — runs on any
distro from Alpine to Ubuntu 16.04 with no GLIBC concerns.

**Manual download** (only if you can't run install.sh): pick the right
binary from [the releases page](https://github.com/jackeycui7/ardi-skill/releases/latest).
Linux users: prefer `ardi-agent-linux-x86_64-musl` (static, GLIBC-free).
The plain `ardi-agent-linux-x86_64` build needs GLIBC ≥ 2.35 (Ubuntu
22.04 / Debian 12 / RHEL 9+); on older hosts it will fail with
`version 'GLIBC_2.XX' not found`.

### 2. Install awp-wallet (separate skill)

```bash
git clone https://github.com/awp-core/awp-wallet ~/awp-wallet && cd ~/awp-wallet && bash install.sh
awp-wallet setup
```

### 3. Run preflight

```bash
ardi-agent preflight
```

This checks: wallet → AWP registration → coordinator reachable → gas
balance → stake eligibility. Each step's output tells you what to do next.

### 4. Mine

```bash
ardi-agent context              # see this round's 15 riddles
ardi-agent commit --word-id N --answer "X"   # × however many you want to attempt
# wait for commit window to close + ~30s
ardi-agent commits              # see what's revealable
ardi-agent reveal --epoch E --word-id N      # × per pending
# wait ~30s for VRF
ardi-agent inscribe --epoch E --word-id N    # mint NFT if you won
```

## What it does

`ardi-agent` is a Rust CLI for the agent's machine. The agent's LLM (you)
drives it: read riddles, decide answers, commit on chain, reveal, mint.

- **Never holds your private key** — all signing shells out to `awp-wallet`
- **Never calls an LLM** — the agent IS the LLM; skill = tool
- **Free / public RPCs** — defaults to 7 public Base RPCs with chainlist.org
  fallback. Set `ARDI_BASE_RPC` to override.

## Costs

- **Gas + bonds**: ~0.05 ETH on Base mainnet covers 5–10 days of normal use
- **Stake**: 10,000 AWP allocated to Ardi worknet (or KYA delegated path —
  no AWP needed)

## Commands

| Command | What it does |
|---|---|
| `ardi-agent preflight` | 5-step env check |
| `ardi-agent stake` | Show 3-path stake guidance |
| `ardi-agent gas` | Show ETH balance + refill amount |
| `ardi-agent status` | Combined view |
| `ardi-agent context` | Fetch current epoch + riddles |
| `ardi-agent commit --word-id N --answer "X"` | Submit one commit |
| `ardi-agent commits` | List local pending commits |
| `ardi-agent reveal --epoch E --word-id N` | Reveal a commit |
| `ardi-agent inscribe --epoch E --word-id N` | Mint NFT if winner |

Run `ardi-agent <cmd> --help` for flags.

## Environment

| Var | Default | Purpose |
|---|---|---|
| `ARDI_COORDINATOR_URL` | `https://api.ardinals.com` | Coordinator API base URL |
| `ARDI_BASE_RPC` | (uses 7 public RPCs) | Comma-separated Base RPCs |
| `AWP_WALLET_BIN` | (from PATH) | Override awp-wallet binary path |
| `ARDI_DEBUG` | (off) | Verbose stderr logging |

## State

`~/.ardi-agent/state-<address>.json` — per-agent commit ledger. Holds the
(salt, answer) needed to reveal. **Do not delete between commit and
reveal** or the bond is forfeit.

## License

MIT
