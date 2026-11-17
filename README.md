# Metric — bug bounty contracts, reviewed together

This repository gathers every smart-contract repository in scope of the
[Metric bug bounty on Immunefi](https://immunefi.com/bug-bounty/metric/scope/#top)
as git submodules, so the whole protocol can be reviewed as **one system**.

> **These contracts are a live bug bounty.** Metric is a decentralized exchange
> for active pools: pools with custom pricing and liquidity that proactively
> change with new information. The program pays up to **$500,000** (Critical)
> and requires a runnable PoC. Read the program's rules before reporting:
> testing on mainnet or public testnets is prohibited — use a local fork.

## Review them together

The repositories are not independent: pools price through the oracle and price
providers, and the periphery (routers, extensions, factories' helpers) calls
both. Most of the in-scope impacts — swaps outside an anchored band, stale or
unsigned price updates accepted, fee-cap and timelock bypasses, theft or
freezing of funds — only show up across these boundaries. **Review the three
in-scope repositories together**, following calls from one into another, rather
than one repository at a time.

| Folder | Upstream | In scope | What it holds |
|---|---|---|---|
| [`pool-contracts/`](pool-contracts) | [Metricxyz/pool-contracts](https://github.com/Metricxyz/pool-contracts) | yes | Pool and factory contracts |
| [`oracle-contracts/`](oracle-contracts) | [Metricxyz/oracle-contracts](https://github.com/Metricxyz/oracle-contracts) | yes | Oracle and price-provider contracts |
| [`periphery-contracts/`](periphery-contracts) | [Metricxyz/periphery-contracts](https://github.com/Metricxyz/periphery-contracts) | yes | Periphery contracts that facilitate the protocol (router, extensions) |
| [`known-issues/`](known-issues) | [Metricxyz/Known_issues](https://github.com/Metricxyz/Known_issues) | **no** — reference | Known issues and the Zellic and Sherlock audit reports. Anything reported there, or sharing a root cause with it, is out of scope. |

## Scope notes (from the program page)

- Out of scope: issues that need a malicious or careless trusted role (factory
  owner, oracle `ADMIN_ROLE`, price-provider factory admins); incorrect or stale
  oracle prices themselves; off-chain services (pushers, keepers, API, SDK, app);
  non-standard ERC-20s; third-party price providers and extensions; MEV within
  slippage; dust rounding below Medium; test files, mocks, scripts and testnet
  deployments; anything already in `known-issues/`.
- Chains: Ethereum and BSC.

The program page is the authority; this summary may lag it.

## Getting the code

```sh
git clone --recurse-submodules https://github.com/Maksandre/metric-bounty-contracts.git
# or, in an existing clone:
git submodule update --init
```

Each submodule is pinned to the commit it had when this repository was
assembled; `git submodule update --remote` moves them to upstream `main`.
Each repository builds with Foundry on its own (`forge build` inside its folder).
