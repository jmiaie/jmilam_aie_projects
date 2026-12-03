# 04. Consensus and block-size impact

This is where hash-based signatures cost the most. Transactions stay close to today's size. Validator votes and the proof that a block was finalized get bigger.

**Everything in this doc labeled "estimate" is arithmetic from the published sizes, not a measurement.** The reference point for timing is the current private testnet, which ran **about 2-second blocks**: 86,325 blocks in the first 48 hours of the soak. `docs/LOAD_TEST.md` also uses 2-second blocks for its byte ceiling. Note that `config.testnet.toml` says `block_time_ms = 400`, while `economics::DEFAULT_TARGET_BLOCK_TIME_MS` is 6,000. The 2-second figure is what was observed.

## How consensus uses signatures today

The current chain uses a Tendermint-style BFT (Byzantine Fault Tolerant) protocol (`src/consensus/bft.rs`):
1. A **proposer** signs the block header (ML-DSA-87).
2. Every validator broadcasts a signed **prevote**, then a signed **precommit** (`ValidatorVote` in `src/core/block.rs`).
3. The next block carries a **`LastCommit`**: the list of `(Address, Signature)` precommits from more than two thirds of stake. Anyone can check that list to confirm finality. This list is the *commit certificate*.

There is no signature aggregation: no BLS, nothing merged. That stays true for Durithos-H, because **no hash-based aggregate signature is standardized**.

## Size inputs

| Item | Bytes | Source |
|---|---|---|
| ML-DSA-87 signature, public key | 4,627, 2,592 | FIPS 204 |
| SLH-DSA-128s signature, public key | 7,856, 32 | FIPS 205 |
| SLH-DSA-128f signature | 17,088 | FIPS 205 |
| SLH-DSA-192s / 256s signature | 16,224 / 29,792 | FIPS 205 |
| SLH-DSA-128-24 signature (draft) | 3,856 | SP 800-230 ipd |
| HSS 2-level H15/H15, W8 signature | 3,284 | computed from RFC 8554 |
| LMS H20 W8 / XMSS-SHA2_20_256 signature | 1,772 / 2,820 | RFC 8554 (computed) / RFC 8391 |
| Transaction body without key and signature | about 61 | 7,280 B measured ML-DSA-87 transfer (`docs/LOAD_TEST.md`) − 2,592 − 4,627 |
| Block transaction budget | 3,145,728 (3 MiB) | `MAX_BLOCK_TX_BYTES`, `src/core/block.rs` |

## 1. Transactions per block and TPS (estimates)

This is the *byte ceiling* only: how many simple transfers fit in 3 MiB. Real throughput is lower. The current chain measured saturation at about 360 to 375 tx/s with smaller ML-DSA-65 transfers on one shared 4-core machine (`docs/LOAD_TEST.md`).

| Account signature | Transfer size (estimate) | Transfers per 3 MiB block | Ceiling at 2 s blocks | Ceiling at 1 s blocks |
|---|---|---|---|---|
| ML-DSA-87 (today) | 7,280 (measured) | 432 | ~216 tx/s | ~432 tx/s |
| **SLH-DSA-128s** | 7,949 | **395** | **~198 tx/s** | ~395 tx/s |
| SLH-DSA-192s | 16,333 | 192 | ~96 tx/s | ~192 tx/s |
| SLH-DSA-256s | 29,917 | 105 | ~52 tx/s | ~105 tx/s |
| SLH-DSA-128f | 17,181 | 183 | ~92 tx/s | ~183 tx/s |
| SLH-DSA-128-24 (draft) | 3,949 | 796 | ~398 tx/s | ~796 tx/s |

**Plain words:** with the 128s default, Durithos-H's per-block ceiling is **about 9% lower** than today's. If everyone chose 256s, it would be about 4 times lower. The block budget could be raised, but that moves the cost to bandwidth and disk.

**Verification CPU (estimate):** 395 transfers × 0.25 ms (SHA2-128s verify on the box) ≈ 0.1 s of one core per block. That spreads across cores. Bytes, not CPU, stay the limit, as they are today.

## 2. Votes and commit certificates (estimates)

Assumptions:
- Quorum q = ⌊2N/3⌋ + 1 signers. The real rule is stake-weighted, so this is a stand-in.
- Each commit-certificate entry is one signature plus a 20-byte address.
- Each node receives each vote once. **Gossip duplicates messages, so real bandwidth is higher.**
- 2-second heights, 43,200 blocks per day, and one round per height.

| Validators N | Vote signature | Commit cert per block | Cert storage per day | Vote traffic in per height (min.) | Avg vote bandwidth (min.) |
|---|---|---|---|---|---|
| 4 (today's testnet) | ML-DSA-87 | 14 KiB | 0.60 GB | 36 KiB | 0.1 Mbit/s |
| 4 | SLH-128f | 50 KiB | 2.22 GB | 134 KiB | 0.5 Mbit/s |
| 20 | ML-DSA-87 | 64 KiB | 2.81 GB | 182 KiB | 0.7 Mbit/s |
| 20 | SLH-128f | 234 KiB | 10.35 GB | 668 KiB | 2.7 Mbit/s |
| 20 | HSS W8 (v2) | 50 KiB | 2.19 GB | 142 KiB | 0.6 Mbit/s |
| 75 (mainnet max) | ML-DSA-87 | 231 KiB | 10.24 GB | 681 KiB | 2.8 Mbit/s |
| 75 | SLH-128f | 852 KiB | **37.7 GB** | 2.4 MiB | 10.3 Mbit/s |
| 75 | SLH-128s | 392 KiB | 17.4 GB | 1.1 MiB | 4.7 Mbit/s |
| 75 | HSS W8 (v2) | 180 KiB | 7.98 GB | 531 KiB | 2.2 Mbit/s |
| 75 | XMSS-SHA2_20 | 141 KiB | 6.26 GB | 416 KiB | 1.7 Mbit/s |

`config.mainnet.toml` sets `max_validators = 75`. "Cert storage per day" assumes every block keeps its full certificate forever.

**Two honest takeaways:**
1. **This is a problem for the current chain too.** At 75 validators and 2-second blocks, ML-DSA-87 commit certificates alone come to about 10 GB per day if kept forever. Hash-based signatures make it about 1.7 to 3.7 times worse. Either way, **certificate pruning or checkpointing is needed before a large validator set**. (Worth a note on the current chain's mainnet checklist.)
2. **Validator signature choice is the biggest lever.** 128f is simple and stateless but heavy. Stateful HSS with slot-synchronized leaves (doc 02) is about 5 times lighter but needs research and review.

### Block time impact
- **Signing time:**
  - SLH-DSA-SHA2-128f signs in about 12 ms on the box, so two votes per height cost about 24 ms. That's fine for 1 to 2 second blocks.
  - 128s at about 245 ms per signature would eat a quarter of a 1-second block per vote. **Don't use "s" sets for votes.**
  - Stateful HSS/XMSS signing takes microseconds to a millisecond (estimate from RFC 8391's hash-call counts).
- **Propagation time:** a 17 KB vote is still a single small message. At 75 validators, an 850 KB commit certificate rides in the next block. On 100 Mbit/s links that adds about 70 ms of transfer per hop (estimate), plus gossip overhead.
- **Estimate:** with 128f votes, **2-second blocks look comfortable up to about 20 to 30 validators, and workable at 75 with pruning.** A 400 ms block target with 75 validators and 128f votes is **not realistic** (estimate). Validate on a multi-region testnet before promising any block time publicly.

## 3. Mitigations

### a. Smaller certificate entries (do it, easy)
Replace the 20-byte address in each entry with a 2-byte **validator index** plus a bitmap of who signed. That saves about 1 KB per block at 75 validators. It's small but free. Public keys never need to travel with votes, because the validator registry holds them (32 to 64 bytes each).

### b. Checkpoint signing and certificate pruning (do it, v1)
- Keep the full commit certificate for each block for a **recent window only**, for example 2 weeks, which covers the unbonding and evidence periods.
- Every K blocks (for example every 1,000), validators sign a **checkpoint**: the block hash plus the validator-set hash. Archive the checkpoint certificate forever.
- New nodes and light clients sync checkpoint to checkpoint, then verify recent blocks fully.
- Storage drops by about K times for history (estimate). At 75 validators with 128f, from about 37.7 GB per day to about 38 MB per day of permanent certificates at K = 1,000.
- The current chain's design notes already planned "periodic SLH-DSA checkpoints off the critical path" for dual signatures (`src/core/dual_signature.rs` header, `docs/VALIDATOR_DUAL_SIGNATURE.md`). This reuses that idea.

### c. Signature offloading, or "segregated witness" (v1 or v2)
- Store signatures in a separate column or file from block bodies, committed to by a Merkle root in the header.
- Full nodes verify the signatures, then may drop old ones. Archive nodes keep them.
- Transaction signatures can be pruned the same way once a block is deep and checkpointed. The signature is 7,856 of a 128s transfer's roughly 7,949 bytes, so about 99% of each transfer could be dropped from history (estimate).
- This trades "every node can re-verify all history" for "nodes trust checkpoints after verifying them once". That is the same trade most modern chains make.

### d. Committee sampling (option)
Each height, a random subset of validators (for example 32) votes, weighted by stake. Certificate size is then capped regardless of N. The cost is that safety analysis gets more complex. Treat it as a research option.

### e. STARK-style aggregation (research, not v1)
- Prove "I checked these 51 signatures and they are all valid" with a hash-based proof system (STARK). Then the block carries one proof instead of 51 signatures.
- This is plausibly post-quantum, because STARKs rest on hashes.
- Ethereum researchers are designing hash-based signatures for exactly this: XMSS variants built to be cheap to prove inside a SNARK (Succinct Non-interactive ARgument of Knowledge) ([ePrint 2025/055](https://eprint.iacr.org/2025/055); [LeanSig, ePrint 2025/1332](https://eprint.iacr.org/2025/1332)). Those designs use SNARK-friendly hashes (Poseidon), which are much younger than SHA-2 or SHA-3.
- **Not standardized, not production-ready for us, and the prover cost is unknown here (unverified).** Watch Ethereum's progress. Revisit after mainnet.

## 4. Recommended v1 consensus profile (summary)

| Setting | v1 value | Why |
|---|---|---|
| Vote and proposal signature | SLH-DSA-SHA2-128f | Stateless and fast enough |
| Validator set at launch | ≤ 20 to 30 | Keeps certificates under about 250 KiB per block (estimate) |
| Block time target | 2 s | Matches what the testnet actually ran |
| Certificate entry | validator index + bitmap | Small, free win |
| Certificate retention | full for 2 weeks, then checkpoint every 1,000 blocks | Bounds disk growth |
| Transaction signature pruning | after a block is checkpointed (option) | About 99% history savings (estimate) |
| v2 track | stateful HSS with slot-synchronized leaves; STARK aggregation research | 5 times smaller votes, then possibly constant-size certificates |
