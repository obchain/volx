# VolX Contracts

Solidity layer that makes the VolX index tradeable: a gTrade-style synthetic
perp where one shared LP vault is counterparty to all long/short bets on
BVOL/EVOL, settled against the index pushed on-chain by a keeper.

**Scope:** testnet demo only — Ethereum Sepolia (chainId `11155111`). Not
audited, not mainnet.

## Layout

```
contracts/
  src/        MockUSDC, VolXOracle, VolXPerpV2 (current), VolXPerp (v1, superseded)
  test/       forge tests
  script/     deploy scripts
  lib/        git-submodule deps (forge-std, openzeppelin-contracts)
```

Deps are pinned git submodules — `forge-std@v1.9.4`,
`openzeppelin-contracts@v5.1.0`. Resolved via `remappings.txt`.

## VolXPerpV2

- LP vault: deposit mUSDC, receive `vxLP` shares, take the other side of trades.
- Leveraged long/short on BVOL and EVOL, with permissionless liquidation.
- Funding: a borrowing fee on open notional, paid to the vault.
- Orders: limit-open, take-profit and stop-loss, executed when the oracle price
  crosses the trigger.

Deployed addresses: [`deployments/sepolia-v2.json`](./deployments/sepolia-v2.json).

## Demo defaults

max leverage **10x** · liquidation at **80%** collateral loss · **0.1%**
open/close fee · funding **0.3%/day** (owner-set, max 10%/day) · oracle scale **1e8** ·
MockUSDC **6 decimals**.

## Local dev

```bash
# from contracts/
forge build           # compile
forge test            # run suite
forge fmt --check     # formatting gate (CI enforces)
```

Clone with submodules (`git submodule update --init --recursive`) or run
`forge install` if `lib/` is empty.
