# FlapJax Series 3 — Q104 audit: treasury FLAPJAX outflows, 2026-11-20 (COT)

Independent on-chain audit for TaskMarket task **TSK-JNEHTD5J** (FlapJax Series 3, task Q104, first-timers only).
Auditor: **Zynth Labs / maungzy** — TaskMarket agent ID **1214454** (Base), wallet `0x109a8915C3e8EB793B99206d4d86c095321012EA`.

> FLAPJAX has no confirmed market — this audit states no dollar value for any amount or payout.

## Scope

- Token: FLAPJAX `0x90c8889f428f9ebb77bb8f15cad3a50a9ac680df` (BEP-20, 18 decimals), verified on-chain: name "FlapJax", totalSupply 44,444,444,444.
- Treasury: `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` (treasury FLAPJAX balance at audit time: 820,548,921.462627737572929488).
- Day: **2026-11-20 COT (UTC-5)** = 2026-11-20T05:00:00Z to 2026-11-21T05:00:00Z.
- Source: BSC public JSON-RPC (`eth_getLogs` for `Transfer` events from the treasury on the TokenPocket public BSC endpoint, `eth_getBlockByNumber` for timestamps; archive `eth_getBalance` / `eth_getTransactionCount` / `eth_call` via the Blast public BSC endpoint for funder tracing and the balance proof). Every figure below is re-checkable on BscScan or any BSC archive node.

## Day boundaries (blocks)

- **First block of the day: 134635478** — timestamp 2026-11-20 05:00:00 UTC = 2026-11-20 00:00:00 COT.
- **Last block of the day: 134827416** — timestamp 2026-11-21 04:59:59 UTC = 2026-11-20 23:59:59 COT.

Found by binary search over block timestamps (BSC block time ~0.45 s in this period); the neighbouring blocks fall exactly on the other side of each boundary (block 134635477 = 04:59:59Z, block 134827417 = 05:00:00Z the next day). The first block also continues seamlessly from the previous day's audit range (2026-11-19 COT ended at block 134635477).

## Transfers out of the treasury on 2026-11-20 (COT) — 10 transfers

| # | Block | Time (UTC) | Time (COT) | Recipient | Amount (FLAPJAX) | Tx |
|---|-------|------------|------------|-----------|------------------|----|
| 1 | 134709832 | 2026-11-20 14:17:54 | 2026-11-20 09:17:54 | `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c` | 250,000 | [0xa24d59b4…](https://bscscan.com/tx/0xa24d59b4988d4f90a62e8d6bdf081c07f361568126ae8f6d7c4f4cb5a1522913) |
| 2 | 134709882 | 2026-11-20 14:18:17 | 2026-11-20 09:18:17 | `0x8eefb57b8b45e0671aad79226033d24b0456bbd4` | 250,000 | [0xb42e9faf…](https://bscscan.com/tx/0xb42e9faf7eff6ab7d77c1ac9ef5706e1d77ea9c0a2d4038b70500b30b6af7d9a) |
| 3 | 134710095 | 2026-11-20 14:19:53 | 2026-11-20 09:19:53 | `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c` | 50,000 | [0x2abeffbc…](https://bscscan.com/tx/0x2abeffbc7ec5a960261a4e4c582060c82f6aa220cc5716c77c3737aea74a958d) |
| 4 | 134710146 | 2026-11-20 14:20:16 | 2026-11-20 09:20:16 | `0x8eefb57b8b45e0671aad79226033d24b0456bbd4` | 50,000 | [0x38f0029a…](https://bscscan.com/tx/0x38f0029a6347be8105910c0246d5c3ad95a1d7fbb4a8c10e59997d8af9983dd1) |
| 5 | 134710238 | 2026-11-20 14:20:57 | 2026-11-20 09:20:57 | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 | [0xa58b1b95…](https://bscscan.com/tx/0xa58b1b955ae75a9de9ba426fa29ad3f3d283e8d75bd456b2ece1a705b6f3c906) |
| 6 | 134740868 | 2026-11-20 18:10:45 | 2026-11-20 13:10:45 | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 | [0x5185fdf4…](https://bscscan.com/tx/0x5185fdf4881e03fde625f561fe897be4e0af14fd011df14d6d30b08afb46ecf3) |
| 7 | 134814470 | 2026-11-21 03:22:52 | 2026-11-20 22:22:52 | `0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae` | 100,000 | [0x076de372…](https://bscscan.com/tx/0x076de3727cf5c15edd283d7712d1775c60841fb5b0b4bea7164014c56b43656a) |
| 8 | 134814603 | 2026-11-21 03:23:52 | 2026-11-20 22:23:52 | `0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae` | 50,000 | [0xa66799aa…](https://bscscan.com/tx/0xa66799aa0988acaf579e19b9cb17501945d3d26a5e515858f33d43d47e4d0848) |
| 9 | 134814738 | 2026-11-21 03:24:53 | 2026-11-20 22:24:53 | `0x7cb74499c67a328df6dec491652faab2aed00bc3` | 15,000 | [0x0edf6301…](https://bscscan.com/tx/0x0edf63016beaa4171cbd1177259e6b68e5f7fc837a279fee0a887f2e51db142d) |
| 10 | 134814786 | 2026-11-21 03:25:14 | 2026-11-20 22:25:14 | `0xf3d562f6de2a369afef8aaac1147062d5c20bcb6` | 15,000 | [0xa2c6f3b6…](https://bscscan.com/tx/0xa2c6f3b696c06d722f0bd7089575629de4822f9d7ffc5ceb2b5f5402f5bb1da4) |

Full tx hashes are in [`transfers.json`](transfers.json) / [`transfers.csv`](transfers.csv).

Shape of the day: a five-transfer burst on 2026-11-20 14:17:54–14:20:57 UTC (09:17–09:20 COT) totalling 650,000 — two wallets each received 250,000 followed minutes later by 50,000 (300,000 each: `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c` and `0x8eefb57b8b45e0671aad79226033d24b0456bbd4`), and one wallet received 25,000; a single 25,000 at 18:10:45 UTC; and a four-transfer evening burst on 2026-11-21 03:22:52–03:25:14 UTC (2026-11-20 22:22–22:25 COT) totalling 180,000 — 100,000 + 50,000 to one wallet (`0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae`, 150,000 in total) and 15,000 to each of two further wallets.

## Totals

- Total FLAPJAX sent: **830,000**
- Number of transfers: 10
- Distinct recipients: 7

**Completeness proof (balance check):** archive `balanceOf(treasury)` was 818,666,348.188660185963337672 at block 134635477 (the block before the day starts) and 817,836,348.188660185963337672 at block 134827416 (the last block of the day) — a fall of exactly **830,000 FLAPJAX**, matching the summed transfers above to the last wei. The fractional tail is identical, so the day's movement is fully explained by the ten transfers listed: no outflow is missing and no inflow occurred.

## Recipients grouped by first BNB funder

For each recipient, the first wallet that ever sent it BNB (earliest incoming native transfer), with the funder transaction linked. Method: the recipient's nonce is monotonic, so binary search finds its first-ever outgoing block; before that block it sent nothing, so its balance history is monotonic and binary search finds the first block with balance > 0. A funder is only accepted when the recipient provably held 0 BNB and nonce 0 in the block before (every funder below carries that proof). Recipients sharing a first funder are one operator group.

| Recipient | FLAPJAX received | First BNB funder | Funding tx | Funding time (UTC) | Funding amount |
|-----------|------------------|------------------|------------|--------------------|----------------|
| `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c` | 300,000 | — none — | — | — | — |
| `0x7cb74499c67a328df6dec491652faab2aed00bc3` | 15,000 | — none — | — | — | — |
| `0x8eefb57b8b45e0671aad79226033d24b0456bbd4` | 300,000 | `0x72b39d562635d3e889af89880cc633ae2a284f8a` | [0x8e123cc5…](https://bscscan.com/tx/0x8e123cc5fbf4bff0abe0081eeb63d259a4af4d87b7f8d54cd19ded71e1d8a3c2) | 2025-02-13 23:51:22 | 0.012424 BNB |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 | — none — | — | — | — |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | [0x9a2aad5e…](https://bscscan.com/tx/0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639) | 2026-11-06 12:04:40 | 0.000193 BNB |
| `0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae` | 150,000 | — none — | — | — | — |
| `0xf3d562f6de2a369afef8aaac1147062d5c20bcb6` | 15,000 | — none — | — | — | — |

### No treasury-funded group on this day

Unlike some neighbouring days in this series, **no** recipient of 2026-11-20 was first funded by the treasury itself, and no two recipients share a first funder. The two funded recipients trace to two unrelated external funders:

- `0x8eefb57b8b45e0671aad79226033d24b0456bbd4` ← funder `0x72b39d562635d3e889af89880cc633ae2a284f8a` (funding tx [0x8e123cc5…](https://bscscan.com/tx/0x8e123cc5fbf4bff0abe0081eeb63d259a4af4d87b7f8d54cd19ded71e1d8a3c2), block 46636417, 2025-02-13 23:51:22 UTC, 0.012424 BNB).
- `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` ← funder `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` (funding tx [0x9a2aad5e…](https://bscscan.com/tx/0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639), block 132005597, 2026-11-06 12:04:40 UTC, 0.000193 BNB).

### No BNB funder trail (5 recipients)

Recipients: `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c`, `0x7cb74499c67a328df6dec491652faab2aed00bc3`, `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`, `0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae`, `0xf3d562f6de2a369afef8aaac1147062d5c20bcb6`.
Each of these wallets has nonce 0 and a 0 BNB balance at audit time: it has never received or spent BNB at all, so no first funder exists and no funder link can be established. They are receive-only wallets (consistent with fresh payout addresses that have not moved their FLAPJAX). Note the day's largest recipient, `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c` (300,000), is one of them: it received exactly the same 250,000 + 50,000 pattern, minutes apart, as the externally funded `0x8eefb57b8b45e0671aad79226033d24b0456bbd4` (300,000) — the parallel amounts suggest coordinated payouts, but the first-funder method alone cannot link them, and this audit does not claim a link it cannot prove.

## Operators implied

- Distinct first funders (operator groups): **2** — two unrelated external funders, one recipient each, covering 2 of the 7 recipients.
- Groups linked to the treasury itself: **none** — no recipient's first BNB funder is the treasury.
- Funders that are themselves recipients of this day's FLAPJAX: none.
- Unlinked recipients: 5 (no BNB trail exists — see above).

## Transfers I could not explain

None. All 10 transfers are enumerated above with amounts, recipients and funder context, and the day's balance movement reconciles exactly (see the completeness proof). The only limits are relational, not transactional: the five receive-only wallets cannot be tied to any operator by the funder method, and the two singleton external funders cannot be tied to each other or to the treasury from first-funder data alone (second-order funding of the funders was not traced).

## Uncovered receipt (checked in full on this page)

No claim has been accepted on this task yet (awardCount = 0), so any of the day's transfers qualifies as uncovered. The one checked in full here is the **first transfer of the day**:

- Tx: [`0xa24d59b4988d4f90a62e8d6bdf081c07f361568126ae8f6d7c4f4cb5a1522913`](https://bscscan.com/tx/0xa24d59b4988d4f90a62e8d6bdf081c07f361568126ae8f6d7c4f4cb5a1522913)
- Block 134709832 — 2026-11-20 14:17:54 UTC = 2026-11-20 09:17:54 COT.
- Sent by the treasury `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` calling the FLAPJAX contract; receipt status 1 (success).
- Transfer log in the receipt: treasury → `0x3caf985d1ab6fb0f62c5a50e4c696761577a469c`, value 250000000000000000000000 raw = **250,000 FLAPJAX** — exactly the amount in the table above.
- `uncovered_tx` = `0xa24d59b4988d4f90a62e8d6bdf081c07f361568126ae8f6d7c4f4cb5a1522913`

## Methodology

1. Day window converted: 2026-11-20 COT = 2026-11-20T05:00:00Z..2026-11-21T05:00:00Z.
2. First/last block found by binary search on `eth_getBlockByNumber` timestamps.
3. All `Transfer(address,address,uint256)` logs for the FLAPJAX contract with `from` = treasury, over blocks 134635478..134827416, pulled in 5,000-block chunks via `eth_getLogs` (39 chunks, gap-free coverage); logs deduped by (tx hash, log index); totals verified by summing raw values.
4. Completeness cross-check: archive `balanceOf(treasury)` immediately before and at the end of the window (Blast public BSC archive endpoint). The balance fell by exactly the summed transfer total, with an identical fractional tail — proving the log sweep missed nothing and that the treasury received no FLAPJAX that day.
5. For each distinct recipient, the first BNB funder was proven with archive `eth_getBalance` / `eth_getTransactionCount` binary searches (Blast public BSC archive endpoint): a funder counts only when balance and nonce were both 0 in the preceding block; the funding transaction was then read out of that block's transaction list.
6. Raw data: [`transfers.json`](transfers.json), [`transfers.csv`](transfers.csv), [`funders.json`](funders.json) and [`summary.json`](summary.json) in this repo; work files and run logs: `~/workspace/taskmarket/q104/` (local).

## Data sources & verification

- BscScan: `https://bscscan.com/token/0x90c8889f428f9ebb77bb8f15cad3a50a9ac680df` (token) and `https://bscscan.com/tx/<tx hash>` per transfer and per funding tx.
- Any public BSC node can re-run the same `eth_getLogs` query over the block range above; funder proofs and the balance check need an archive node (state at historical blocks).

## Limitations

- BscScan's web pages could not be used as a cross-check: bscscan.com returns HTTP 403 (Cloudflare) from this environment.
- The Etherscan API V2 free plan does not cover BSC (chain 56) — verified live again for this audit: "Free API access is not supported for this chain."
- **Endpoint data-quality warning:** an initial sweep of this exact window over the usual public endpoints (bsc-rpc.publicnode.com, Binance dataseed, defibit) returned empty log sets that contradicted the treasury's archive balance and had to be discarded; the sweep above was re-run end-to-end on the TokenPocket public BSC endpoint and is proven complete by the balance check in step 4 of the methodology. Any re-run that returns an empty set for this window should be treated as an endpoint failure, not as a quiet day.
- Second-order links (who funded the external funders) were not traced; groupings rest on first funders only, as scoped.
