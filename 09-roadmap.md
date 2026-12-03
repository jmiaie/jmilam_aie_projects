# 09. Roadmap, effort, risks and open questions

**All effort figures are estimates.** "Engineer-weeks" means one experienced Rust engineer working full time, or an agent-assisted equivalent with human review. These are ranges, not commitments. Nothing here starts without Jeff's approval. Every change follows the standing rules: one small pull request per item, squash-merge only with Jeff's OK, minimal CI under the Actions cap, and no testnet changes without approval.

## Phases

| Phase | What | Output | Effort (estimate) | Depends on |
|---|---|---|---|---|
| **0. Decide** | Answer the open questions below: security level default, 20- vs 32-byte addresses, validator scheme for v1, A-vs-C path | A one-page decision record | 1–2 weeks of calendar time, a few hours of Jeff's time | This package |
| **1. Crypto policy and formats** | 2-byte suite ids. Policy table in chain state. SHA2 SLH-DSA suites (add SHA2-128s/128f/192s/256s to the existing SHAKE ones). `address_v2` plus EVM alias. Transaction v2 with `Authorization`. `RotateKey`. Domain separation. | A `hash-only` genesis profile that boots a local 4-node network | 4–8 eng-weeks | 0 |
| **2. Validator signatures** | 128f hot keys and a 256s identity key. Proposer, prevote and precommit signing. Validator index and bitmap in certificates. Checkpoint certificates and pruning. | Local network finalizing with hash-only votes | 4–8 eng-weeks | 1 |
| **3. Transport** | Hash-based handshake authentication with a separate transport key (issue #42). KEM suite byte. Optional validator PSK. Tests for downgrade refusal. | Hybrid ML-KEM + X25519 (+ PSK), authenticated with SLH-DSA | 2–4 eng-weeks | 1 |
| **4. EVM** | `0x01` fails closed. `SLH_VERIFY` precompile with benchmarked gas. Native multisig. `Contract` authorization with a gas cap. Developer docs. | Contracts can verify hash-based signatures | 4–8 eng-weeks | 1 |
| **5. Wallet and explorer** | Seed phrase, deterministic SLH-DSA keys, encrypted key files, address book export for watch-only. Explorer shows suites and 32-byte addresses. | Usable testnet wallet | 3–6 eng-weeks | 1 |
| **6. Testnet and soak** | A multi-region testnet (at least 3 regions, 7 to 20 validators). 72-hour soak. Load ramp. Measure real vote bandwidth, block time and storage against doc 04's estimates. | A soak report like the Dec 4 one | 3–5 weeks calendar; server cost to be quoted before starting | 2–5 |
| **7. External audit** | An independent review of crypto use, consensus changes and the precompile, plus fixes | Audit report | Vendor-dependent: often 4–8 weeks plus fix time (estimate; get quotes) | 6 |
| **R1. Research: stateful validator keys** | HSS/LMS with slot-synchronized leaves. Round cap. Remote signer. Formal review by a hash-based signature expert. | A go or no-go memo, then a v2 suite | 6–12 eng-weeks plus expert time | 2 |
| **R2. Research: STARK aggregation** | Prototype proving N signature checks in a STARK. Measure prover cost. Follow the Ethereum leanSig work. | Feasibility memo | Months, open-ended | 2 |
| **R3. Watch: new standards** | SP 800-230 final (smaller SLH-DSA), FIPS 207 (HQC), any non-lattice signature from NIST's additional signatures process | Activate suites by governance | Small per item | 1 |

**Rough total to a public Durithos-H testnet:** phases 0–6 come to about **20–40 engineer-weeks** (estimate). With parallel agent work and one human reviewer, that is roughly **4–8 months of calendar time**. Add the audit before any mainnet. The January 2027 public release stays on the current design.

## Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Vote bandwidth and certificate size hurt block time with many validators | Medium–high | High | Start with ≤ 20–30 validators, use checkpoints and pruning, and pursue R1 |
| Stateful key reuse (if R1 adopted) | Low with slot-tying | High | Slot-tied leaves, save-before-send, no restore of state, and an expert review |
| Users confused by bigger transactions and fees at 192s/256s | Medium | Medium | 128s default, with clear wallet guidance |
| SP 800-230 or FIPS 207 change before final | Medium | Low | Suite ids reserved, not activated until final |
| A hash function weakness (SHA-2 or SHA-3) | Very low | Very high | Both families supported, mixed treasury keys, rotation |
| Overclaiming in marketing ("hash-only chain") | Medium | High (credibility, legal) | Approved wording in docs 01 and 03. The transport is hybrid, not hash-only. |
| Breaking EVM tooling expectations (`ecrecover`, 20-byte addresses) | High | Medium | Fail-closed `0x01`, `SLH_VERIFY`, EVM alias, developer docs |
| Two designs splitting a one-person team's attention | High | Medium | Same repo, genesis profile, and an A-vs-C decision at the pre-mainnet review |
| Implementation bugs in new code | Medium | High | Fuzzing, ACVP vectors, external audit |
| Hardware wallets can't sign SLH-DSA fast enough | Medium | Medium | Software wallets first; talk to vendors early |

## Open questions for Jeff

1. **Default security level for user accounts:** category 1 (128s, about 8 KB per transaction, recommended) or category 5 (256s, about 30 KB per transaction, about 4 times lower throughput)?
2. **Addresses:** 32-byte native addresses with a 20-byte EVM alias (recommended), or 20 bytes everywhere for simplicity?
3. **Validators at v1:** stateless 128f (simple, heavier), or wait for the stateful research (lighter, riskier)?
4. **Path:** A (Durithos-H becomes the mainnet design) or C (launch current design, converge by governance)? Recommended: decide at the pre-mainnet review.
5. **Validator mesh PSK:** OK to ask validators to run a pairwise pre-shared-key setup?
6. **Licensing:** should the hash-based variant stay proprietary like today's repo, or be open source? This affects whether a separate repo makes sense.
7. **Round cap:** what should consensus do after N rounds at one height (needed for slot-tied stateful keys)?

## Open technical questions (for the build team)
- Exact Solidity behavior when `0x01` reverts (doc 07).
- The `fips205` crate's internal API for deterministic key generation (doc 06).
- SLH-DSA timings on phones and hardware wallets.
- Real gossip duplication factor on the current P2P stack, to turn doc 04's minimum bandwidth into an expected one.
- Whether 42002 is free on public chain registries.
