# 08. Migration and coexistence with the current chain

## Where things stand (Dec 3, 2026)
- The current chain (HybridChain, soon Durithos) runs a **private testnet**, chain id 42001, on hc-testnet-1. Its soak ends Dec 4. A **public testnet release** is planned for mid-to-late January 2027.
- **There is no mainnet and no token with value.** That is the most important fact here. Nothing needs to be "migrated" in the money sense yet.
- The current chain already accepts SLH-DSA-128s and SLH-DSA-256s account keys, and it already has the `MigrateAlgorithm` governance path. So the gap between the two designs is smaller than "two chains" sounds.

## Three ways the two can relate

### Option A: Durithos-H becomes the mainnet design (one chain)
Run the January public testnet on the current design as planned. Build Durithos-H as a second testnet profile in parallel. Before mainnet, pick one genesis.
- **Pros:** simplest for users. One token, one chain, no bridge.
- **Cons:** the decision must be made before mainnet, and Durithos-H needs its own soak and audit first, which pushes mainnet out (doc 09).

### Option B: two separate chains with a bridge
Durithos (ML-DSA) launches mainnet, and Durithos-H launches later as a sister chain.
- **Pros:** each chain can be marketed on its own terms.
- **Cons:** **bridges are the most-hacked part of crypto.** A bridge needs light clients on both sides:
  - an `ML_DSA_VERIFY` precompile on Durithos-H, to check Durithos commits;
  - an `SLH_VERIFY` precompile on Durithos, to check Durithos-H commits.
  It also splits liquidity and community, and it doubles operations for a one-person team. **Not recommended.**

### Option C: converge (the current chain grows into Durithos-H)
Launch the current design, but with Durithos-H's agility features (suite ids, `RotateKey`, policy in chain state). Then move to hash-based by governance:
1. **Validators dual-sign** (ML-DSA + SLH-DSA, both must verify), using the existing `src/core/dual_signature.rs` primitive. This is issues #41 and #42 and is already planned.
2. **New accounts default to SLH-DSA.** Wallets offer `RotateKey` from ML-DSA to SLH-DSA.
3. **Validators drop ML-DSA,** leaving hash-only votes.
4. **ML-DSA is retired for spending** after a long grace period, via `MigrateAlgorithm`.
- **Pros:** no new genesis after mainnet, no bridge, and it can respond to lattice news at the speed of governance.
- **Cons:** the chain carries both crypto families for a while, which adds code and attack surface. A hard date on step 4 is politically difficult once people hold ML-DSA accounts.

## Recommendation
**Keep the January plan unchanged. Build Durithos-H as a second genesis profile in the same repo. Design the current chain's mainnet so Option C stays possible. Make the A-vs-C decision at the pre-mainnet review.**

That keeps the choice reversible. If lattice news gets worse before mainnet, launch Durithos-H (A). If it stays "galactic", launch the current design and converge later (C). Either way, the shared codebase means fixes flow both ways.

## Concrete coexistence mechanics

| Item | Proposal |
|---|---|
| Repo | Same repo, `jmiaie/hybrid-blockchain-private`. A Cargo feature or genesis profile `hash-only` selects the crypto policy. No fork. |
| Chain id | A **new** id for the Durithos-H testnet, for example **42002 (placeholder; check it isn't already used on public chain registries before announcing; unverified)**. Never reuse 42001. |
| Genesis hash binding | Already in the code (domain-bound signatures). It keeps the two networks' signatures from replaying on each other, together with the chain id and suite id in every signed message (doc 05). |
| Binaries | One `quantum-node` binary (or its renamed successor) that refuses to start if config and genesis profile disagree. That matches today's "refuses to start" pattern for block-time mismatches. |
| Testnet balances | Fresh faucet genesis. No snapshot of 42001 balances; they have no value. |
| Token economics | Separate decision. A token and economics reset package is being prepared alongside this one. Durithos-H's crypto design doesn't depend on it. |
| Explorer | `jmiaie/hybridchain-explorer` needs to understand 32-byte addresses, suite ids and bigger signatures. Show the suite on every transaction. |
| Wallet | `qh-wallet` gains seed support and SLH-DSA-SHA2 defaults (doc 06). Both chains share the wallet, keyed by chain id. |

## If Option C is chosen after mainnet: moving a holder's funds
1. The holder's wallet derives a new SLH-DSA key from its seed (doc 06).
2. The wallet sends `RotateKey { new_suite_id, new_public_key }` **signed by the old ML-DSA key**.
3. The address and balance stay the same, and the new key controls the account from block H + delay.
4. Holders who never rotate keep working until the governance grace period ends. After that, their funds are frozen, not lost. A later governance vote could allow a recovery path, for example proving knowledge of the seed with a hash-based proof. That is a research item, and the exact policy is an open question.

## What NOT to do
- Don't rename the repo, code or docs to "Durithos-H" or "Durithos" until the trademark attorney clears the name. "Durithos-H" is a working label in these design docs only.
- Don't run a Durithos-H node on hc-testnet-1 while the current soak and the Dec 4 plan are running.
- Don't promise a mainnet date for Durithos-H before its testnet soak and external audit (doc 09).
