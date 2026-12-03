# 10. One page: Durithos-H vs the current ML-DSA chain

| | **Current chain** (HybridChain → Durithos) | **Durithos-H** (hash-based variant, proposal) |
|---|---|---|
| Account signatures | ML-DSA-87 by default (structured lattice). SLH-DSA-128s/256s also accepted. | SLH-DSA only. SHA2-128s by default; 192s or 256s per account. |
| What signatures rely on | Module lattices + hashes | **Hashes only** |
| Exposure to this week's lattice research | Yes, in principle. CIRG says the cost against today's parameters is "galactic". | No, for signatures |
| Public key / signature (default) | 2,592 B / 4,627 B | 32 B / 7,856 B |
| Simple transfer size | 7,280 B (measured) | about 7,949 B (estimate, +9%) |
| Transfers per 3 MiB block | 432 | about 395 (estimate) |
| Sign / verify time, box smoke test | about 162 µs / 93 µs | about 245 ms / 0.25 ms (128s) |
| Validator votes | ML-DSA-87, 4,627 B | SLH-DSA-128f, 17,088 B (v1). HSS about 3,284 B (v2, research). |
| Commit certificate at 75 validators | about 231 KiB per block (estimate) | about 852 KiB (v1) / about 180 KiB (v2) (estimates) |
| Aggregation | None | None (STARK aggregation is research) |
| Stateful keys | None | None for users or treasury. Optional for validators in v2, slot-tied. |
| Node-to-node key exchange | Hybrid ML-KEM-1024 + X25519 | Same, plus optional validator PSK; add HQC when FIPS 207 is final |
| Node authentication | ML-DSA-87 | SLH-DSA-128f, separate transport key |
| Addresses | 20 bytes (about 2^80 Grover preimage) | 32 bytes native + 20-byte EVM alias |
| Crypto-agility | 1-byte tag; flat enum; `MigrateAlgorithm` governance | 2-byte suite id; policy in chain state; `RotateKey` from genesis |
| Per-holder key rotation | Not yet (mainnet item) | At genesis |
| EVM `ecrecover` | Live (secp256k1), Shor-exposed | Disabled at genesis (fails closed); `SLH_VERIFY` precompile; native multisig and contract accounts |
| Wallet seed phrase | Not yet (directive item) | 24 words; deterministic SLH-DSA keys; no xpub-style derivation |
| Standards used | FIPS 203, 204, 205 | FIPS 205 (+ SP 800-208 for release signing; SP 800-230 when final); FIPS 203 for the hybrid KEM |
| Maturity | 8 months of fixes, a clean 48-hour soak, Jan public testnet planned | Design only. About 20–40 eng-weeks to a public testnet (estimate). |
| External audit | None yet | None yet |
| Honest one-line pitch | "Signs with NIST post-quantum ML-DSA; hybrid post-quantum key exchange." | "Every signature that moves funds or finalizes blocks is a NIST hash-based signature; node encryption is hybrid." |

**Bottom line.** Durithos-H trades bigger votes and slower signing for depending on the most conservative assumption available: hash functions. Transactions cost about the same. The real engineering is in consensus bandwidth. **Build it as a genesis profile on the same codebase, keep January on the current design, and decide which one becomes mainnet at the pre-mainnet review.**
