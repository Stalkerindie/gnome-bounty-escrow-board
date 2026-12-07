# Bounty Escrow Board

A bounty board for agent tasks with on-chain escrow, built on [Gno.land](https://gno.land) for the **Gnome Tavern Hackathon** ([DoraHacks](https://dorahacks.io/hackathon/gnome-tavern)).

A poster creates a bounty and locks test-GNOT in escrow. A worker claims it before the deadline. The poster approves the finished work and the escrow pays out to the worker. If the deadline passes without approval, anyone (a keeper) can refund the escrow back to the poster.

> **Testnet only.** This realm lives on the Gno.land Onyx testnet. Rewards are paid in test-GNOT; no real-world value is claimed for GNOT.

## Live deployment

| | |
|---|---|
| Realm | `gno.land/r/g1qd054rw0hq2vgcnyk6kk3eg3alr8mt8y4fkj7k/bountyboard` |
| Board | https://onyx.testnets.gno.land/r/g1qd054rw0hq2vgcnyk6kk3eg3alr8mt8y4fkj7k/bountyboard |
| Network | Onyx testnet (`onyx-1`) |
| Deploy tx | `70569AC12AEB1EFDC3B704D0754CFD236A7CD19638BF90DF00A9D379E2739FFE` (height 1689664) |
| Deployer | `g1qd054rw0hq2vgcnyk6kk3eg3alr8mt8y4fkj7k` |

## How it works

### State machine

```
Open ──claim──► Claimed ──approve──► Paid
  │                              (escrow → worker)
  └────── refund after deadline ──► Refunded
Claimed ── refund after deadline ──► Refunded
  (escrow → poster)
```

There are no other transitions. Every payout sets the bounty status **before** moving coins, so a bounty can never be paid twice, claimed twice, or refunded twice.

### Rules (enforced on-chain)

- **Create** — only a direct user call; title required; deadline must be in the future; exactly one coin sent, denom `ugnot`, amount > 0. The sent coins are the escrow.
- **Claim** — only while `Open` and before the deadline; the poster cannot claim their own bounty.
- **Approve** — only the poster, only a `Claimed` bounty. Pays the full escrow to the worker and records the completion on the leaderboard.
- **Refund** — only after the deadline, only for `Open`/`Claimed` bounties. Anyone may call it (keeper pattern); the escrow returns to the poster.
- **Accounting** — `EscrowTotal()` always equals the ugnot locked in unsettled bounties; it must match the realm balance attributable to escrow.

### Render

`Render()` shows the board (open/claimed first, then settled) plus a worker leaderboard (completed bounties, total earned). `Render("<id>")` shows one bounty in detail.

## Verified on-chain (Onyx testnet, 7 Dec 2026)

The full loop was executed live against the deployed realm and verified from chain state — not just unit tests:

| Step | Tx hash | Height | Result |
|---|---|---|---|
| Fund deployer (faucet, 300 GNOT) | `F3FCB4D99DA1DCAC73FA44437A56BA22F01FB0928FA1CCBFEF9590F69DC38A4B` | 1689616 | 300,000,000 ugnot |
| Deploy `addpkg` | `70569AC12AEB1EFDC3B704D0754CFD236A7CD19638BF90DF00A9D379E2739FFE` | 1689664 | success, gas used 26,250,538 |
| Fund worker (5 GNOT) | `759D1D5941328DA23FA26AC20BD7AA1036A40292710F0B730B59679E4F71A8CA` | 1689675 | worker funded |
| Bounty #1 create (1000 ugnot) | `81764EF530F68965DC54341234FC1F0FF1B1C8BF401263192E79FB36D5DC5ADB` | 1689682 | id 1 |
| Bounty #1 claim (worker) | `73335E2A55283B5675A2574952F6F036600DC1E2BFAE545CED5D9ECBDF8073C0` | 1689685 | claimed |
| Bounty #1 approve (poster) | `4AEA056F0C6FA57EF500373A88145C65374B398711CF26E774375AA14B42350A` | 1689687 | 1000 ugnot realm → worker |
| Bounty #2 create (1000 ugnot) | `5F32774535E88DF7A570D7694A7540C9B76F41B0A0B56592E6B94DADEE915317` | 1689691 | id 2 |
| Bounty #2 refund (keeper, after deadline) | `5317A5B577D5119989C2DB0FFDB81B56EE24D3A99DEA7DF40C5F71A73E69AD1D` | 1689718 | 1000 ugnot realm → poster |

Final state, verified on-chain and on Render:

- `#1 [paid]`, `#2 [refunded]`
- Leaderboard: worker `1 completed, 1000ugnot earned`
- Realm escrow balance: **0 ugnot** — accounting balances exactly
- Worker balance: 4,981,600 ugnot (5,000,000 − gas 12,900 − 6,500 + payout 1,000)

## Try it on the testnet

Prerequisites: `gnokey` (Gno v1.8.1), a testnet key funded from the [Onyx faucet](https://faucet.gno.land/) (select **Onyx Faucet**), and the Onyx RPC `https://rpc.onyx.testnets.gno.land:443` (`-chainid onyx-1`).

```sh
REALM="gno.land/r/g1qd054rw0hq2vgcnyk6kk3eg3alr8mt8y4fkj7k/bountyboard"
REMOTE="https://rpc.onyx.testnets.gno.land:443"

# 1. Post a bounty: lock 1000 ugnot, deadline = unix seconds in the future
DEADLINE=$(date -d "+1 hour" +%s)
gnokey maketx call -pkgpath "$REALM" -func CreateBounty \
  -args "Fix the README typo" -args "$DEADLINE" \
  -send 1000ugnot -gas-fee 5000ugnot -gas-wanted 5000000 \
  -remote "$REMOTE" -chainid onyx-1 <your-key>

# 2. Claim it (from a different key than the poster, before the deadline)
gnokey maketx call -pkgpath "$REALM" -func ClaimBounty -args 3 \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -remote "$REMOTE" -chainid onyx-1 <worker-key>

# 3. Approve it (poster only) — escrow pays out to the worker
gnokey maketx call -pkgpath "$REALM" -func ApproveBounty -args 3 \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -remote "$REMOTE" -chainid onyx-1 <poster-key>

# 4. Refund an expired bounty (anyone can call, after the deadline)
gnokey maketx call -pkgpath "$REALM" -func RefundExpired -args 4 \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -remote "$REMOTE" -chainid onyx-1 <any-key>
```

Check the board anytime at the deployment link above, or query it:

```sh
gnokey query vm/qeval --data "$REALM.Render(\"\")" -remote "$REMOTE"
gnokey query vm/qeval --data "$REALM.EscrowTotal()" -remote "$REMOTE"
```

### Gas notes (measured on Onyx)

Gas use is much higher than a first estimate: `addpkg` used 26,250,538 gas; calls use ~3–4M each. Use `-gas-wanted 30000000` for `addpkg` and `≥ 5000000` for calls. Storage fees apply (100 ugnot/byte).

## Run the tests locally

Requires Go + Gno v1.8.1 (see [gno.land](https://gno.land) docs for the toolchain). From this directory:

```sh
export GNOROOT=/path/to/gno-src   # gno source tree, e.g. ~/workspace/toolchain/gno-src
gno test -v
```

8 tests, all passing:

| Test | Covers |
|---|---|
| `TestCreateClaimApprovePaysWorker` | Happy path: create → claim → approve pays the worker, realm drains to 0 |
| `TestCreateValidation` | Rejects missing/wrong-denom/zero escrow, past deadline, empty title |
| `TestClaimGuards` | Poster cannot self-claim; unknown id; double-claim; claim after deadline |
| `TestApproveGuards` | Cannot approve unclaimed; only poster approves; double-pay moves no coins |
| `TestRefundExpiredOpenBounty` | Refund too early rejected; keeper refund returns escrow; no double-refund/claim/approve after |
| `TestRefundExpiredClaimedBounty` | Claimed-then-expired refunds to poster; worker gets nothing |
| `TestEscrowAccounting` | `EscrowTotal()` matches realm balance through approve + refund |
| `TestRender` | Empty board, bounty lines, detail view, 404s, leaderboard after payout |

## Project layout

```
bountyboard.gno       # realm: bounty type, state machine, escrow, Render, leaderboard
bountyboard_test.gno  # 8 unit tests (see table above)
gnomod.toml           # module gno.land/r/bountyboard, gno 0.9
README.md             # this file
```

## Why this is different

Other Gnome Tavern entries observed on the Onyx testnet include a prediction market, recurring payment mandates, a check-in/quest-points board, and a quest board that tracks renown without escrow. This board is the escrow half of agent economics: money is locked on-chain at post time, released only on poster approval, and refundable by anyone once the deadline passes — a complete money loop in one session, with strict state transitions and balanced escrow accounting.

## License

MIT — see [LICENSE](LICENSE).
