# Chain registry drafts (NOT submitted)

Drafts of the three entries for https://github.com/ethereum-lists/chains,
one file per chain id (`_data/chains/eip155-<id>.json`). Nothing here has
been filed. Replace every PLACEHOLDER and re-check the open items below
before filing.

## Open items (decide before filing)

1. **Names and short names.** `QuantumHybrid ...` / `qh`, `qh-test`,
   `qh-hash` are working choices. All six are free in the registry data of
   2026-12-05 (also: no chain uses the symbol QHT, none the name Durithos).
   Use the trademark-cleared name instead if you have it; the registry
   keeps the old name in its history.
2. **infoURL.** A public page about the project. Required; nothing filed
   without it.
3. **rpc is empty.** Add the public RPC URL of each network when it
   exists. Whether the registry's checks accept an empty list for
   `incubating` is NOT verified; read the CI output on the pull request.
4. **Decimals.** The node reports balances in base units with 9 decimals
   (`eth_getBalance` returns the raw 9-decimal amount; `economics::DECIMALS`
   = 9), so 9 is the honest value and is what is drafted. Wallets such as
   MetaMask may insist on 18 for a custom network; that is NOT verified and
   would be a real compatibility question for the public testnet (an
   18-decimal EVM view would need a scaling layer in the RPC). Treat it as
   open.
5. **Icon and explorer** are optional; left out.
6. **Soak ids 48003-48009** are deliberately not registered.

## Filing (from the organization account)

1. Fork `ethereum-lists/chains` into the organization.
2. Copy the three files to `_data/chains/` and run, in the fork, the
   checks the README names: `./gradlew run` and
   `npx prettier --write _data/chains/eip155-480*.json`.
3. One pull request with the three files. First pull request gets the id.
4. Before filing, re-check the ids are still free (chainid.network
   `chains_mini.json`, entries 48000 to 48009).
