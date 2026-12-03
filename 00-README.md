# Durithos-H: a blockchain built around hash-based signatures only

**Design docs only.** Working name "Durithos-H" (H for hash-based). Durithos itself is still waiting on trademark clearance, so nothing here renames anything.
Prepared Dec 3, 2026 (PT) for Jeff Milam by Blockchain Bot. No repo, branch, CI run, or testnet was touched.

**Acronyms on this page:**
- **NIST:** the U.S. National Institute of Standards and Technology.
- **ML-DSA:** Module-Lattice Digital Signature Algorithm (FIPS 204).
- **ML-KEM:** Module-Lattice Key-Encapsulation Mechanism (FIPS 203).
- **SLH-DSA:** Stateless Hash-based Digital Signature Algorithm (FIPS 205).
- **XMSS / LMS / HSS:** the stateful hash-based schemes in NIST SP 800-208 (eXtended Merkle Signature Scheme, Leighton-Micali Signatures, Hierarchical Signature System).
- **KEM:** key encapsulation mechanism, a way for two machines to agree on a secret key.
- **HQC:** Hamming Quasi-Cyclic, a code-based KEM.
- **PSK:** pre-shared key.
- **EVM:** Ethereum Virtual Machine.
- **BFT:** Byzantine Fault Tolerant consensus.
- **TPS:** transactions per second.

---

## The short version (executive summary)

**What it is.** HybridChain (soon Durithos) signs everything with ML-DSA. ML-DSA is a NIST post-quantum signature built on a kind of math called *structured lattices*. Durithos-H is the same idea with one big swap. Every signature that controls money or consensus would be *hash-based*. That means its security depends only on the hash function (like SHA-256 or SHA3) behaving the way we expect. No lattices, no elliptic curves, no other hard-math problems.

**Why look at it now.** On Dec 2, 2026, eight large companies and the NSA pushed everyone to move to the NIST post-quantum standards. The same week, Anthropic reported a quantum attack idea against *module lattices*, the family under ML-DSA and ML-KEM. CIRG (the Cryptography Incident Review Group) reviewed it. They called the attack's cost against today's NIST parameter sets "galactic", meaning far beyond anything practical, and still told people to keep migrating ([CIRG](https://cirg.org/statements/1/)). They also said it is "reasonable to expect" the attack will improve, and they encouraged systems that mix different kinds of math and can swap algorithms quickly. Hash-based signatures are the most conservative option we have, because hash functions are the most studied building block in cryptography.

**The honest catch.** There are three:
1. **Signatures get bigger or slower.** The smallest standard stateless hash-based signature, SLH-DSA-128s, is 7,856 bytes. That is still close to today's per-transaction cost, because its public key is only 32 bytes. Higher security levels cost 2 to 4 times more bytes.
2. **"Hash-only" is impossible for encryption between nodes.** No standardized key exchange is built purely from hashes. The network layer has to borrow something else (see doc 03).
3. **There is no standard way to merge many signatures into one.** Validator votes stay individual, and that costs bandwidth and disk (see doc 04).

**Verdict.**
- A hash-based chain is **buildable and reasonable**. The everyday transaction cost is close to today's when SLH-DSA-128s is used.
- The real costs are in **consensus**: votes and commit certificates get 2 to 4 times bigger with stateless signatures. The crypto choice for **validators** is the hardest design question.
- **Recommendation: build it as a new genesis on the existing codebase, not as a fresh repo.** Details are below.

## Recommendation: new genesis on the existing codebase, not a fresh repo

**Recommended:** a "hash-based genesis profile" on top of `jmiaie/hybrid-blockchain-private`. That means a new chain ID, a new genesis file, and a crypto policy that accepts only hash-based signature suites. The code changes land behind a feature flag or profile in the same repo.

Why:
1. **Most of the work already done is not crypto.** At `ba21cfb`, `src/` is about 95,400 lines of Rust. `src/crypto` is about 1,350 of them, `src/vm` about 1,300 and `src/wallet` about 460. Consensus, networking, storage, economics, the mempool, RPC and eight months of fixes have nothing to do with which signature you pick. A fresh repo throws all of that away. (Line counts come from `git show ba21cfb:<file> | wc -l` over every `.rs` file.)
2. **The hash-based pieces are already partly there.**
   - The chain already accepts SLH-DSA-128s and SLH-DSA-256s account keys. They are FIPS 205 (Federal Information Processing Standard 205), via the `fips205` 0.4.1 crate.
   - Keys, signatures and addresses already carry an algorithm tag.
   - A tested ML-DSA + SLH-DSA dual-signature primitive exists in `src/core/dual_signature.rs` (issues #41 and #42).
   - The `MigrateAlgorithm` governance path already exists.
3. **The two chains then share fixes.** A consensus bug fixed once is fixed for both. A fresh repo means maintaining two codebases with a team of one human plus agents.
4. **Testnet tokens have no value,** so there is nothing to migrate on the money side. A new genesis is cheap.
5. **IP is not a reason to split.** The planned Durithos Labs IP assignment would cover the codebase either way. A fresh repo written with the same knowledge would still be a derivative work. Ask the attorney rather than relying on a new repo for separation.

When a fresh repo *would* make sense:
- If you want a fundamentally different consensus design. One example is an "aggregation-first" chain where every block carries a STARK proof of the validator signatures. A STARK (Scalable Transparent ARgument of Knowledge) is a hash-based proof system. That changes block structure, sync and light clients deeply enough that a clean start could be simpler.
- If you want the hash-based chain to be open source while HybridChain stays proprietary.

Neither is needed for the plan in these docs.

## The design in one table

| Area | Choice in this package | Doc |
|---|---|---|
| User accounts | SLH-DSA-SHA2-128s by default. 192s and 256s can be chosen per account. | [02](02-signature-schemes.md) |
| Validators (votes) | v1: SLH-DSA-SHA2-128f, stateless and simple. v2 (research): stateful XMSS or LMS keys whose position is tied to the consensus slot. | [02](02-signature-schemes.md), [04](04-consensus-and-block-size.md) |
| Treasury and governance | SLH-DSA-SHA2-256s in an M-of-N multisig. | [02](02-signature-schemes.md) |
| Node-to-node encryption | Hybrid ML-KEM-1024 + X25519, with an optional pre-shared key for the validator mesh. Add HQC when FIPS 207 is final. Authentication uses hash-based signatures only. | [03](03-key-exchange-and-transport.md) |
| Addresses and transactions | 32-byte addresses, a 2-byte suite id on every key and signature, and a 20-byte EVM alias. | [05](05-address-tx-format-and-agility.md) |
| Wallets | 24-word seed, deterministic SLH-DSA keys, no BIP-32-style public derivation. | [06](06-wallet-and-key-management.md) |
| EVM | `ecrecover` turned off at genesis, a hash-based verify precompile, and native account abstraction. | [07](07-evm-compatibility.md) |

## Files in this package

| # | File | What it covers |
|---|---|---|
| 00 | `00-README.md` | This page: summary, recommendation, index |
| 01 | [`01-threat-model.md`](01-threat-model.md) | What hash-based gets you, and what it doesn't |
| 02 | [`02-signature-schemes.md`](02-signature-schemes.md) | SLH-DSA vs XMSS/LMS, exact sizes, measured speeds, who uses what |
| 03 | [`03-key-exchange-and-transport.md`](03-key-exchange-and-transport.md) | Options for encrypting node-to-node links, and the recommendation |
| 04 | [`04-consensus-and-block-size.md`](04-consensus-and-block-size.md) | Votes, commit certificates, bandwidth, storage, throughput estimates |
| 05 | [`05-address-tx-format-and-agility.md`](05-address-tx-format-and-agility.md) | Address and transaction format, suite ids, swapping algorithms later |
| 06 | [`06-wallet-and-key-management.md`](06-wallet-and-key-management.md) | Seeds, key derivation, tracking stateful keys |
| 07 | [`07-evm-compatibility.md`](07-evm-compatibility.md) | Why `ecrecover` can't exist, the verify precompile, account abstraction |
| 08 | [`08-migration-and-coexistence.md`](08-migration-and-coexistence.md) | How it lives next to the current chain |
| 09 | [`09-roadmap.md`](09-roadmap.md) | Phases, effort estimates, risks, open questions |
| 10 | [`10-comparison-one-pager.md`](10-comparison-one-pager.md) | One page: Durithos-H vs the current ML-DSA chain |
| — | [`SOURCES.md`](SOURCES.md) | Every source, with links |
| — | `_sources/` | Local copies of the primary documents used to check numbers |
| — | `bench-scratch/` | The tiny SLH-DSA timing program and its output (see doc 02) |

## How to read the numbers

- **Sizes** (keys, signatures) come from the standards themselves: FIPS 205, SP 800-208, and RFCs 8391 and 8554. They were checked against the PDFs and RFC text stored in `_sources/`.
- **Speeds** come from two places, labeled where used:
  1. The SPHINCS+ round 3.1 specification's cycle counts.
  2. A **smoke test I ran on the shared box today** with the same `fips205` 0.4.1 crate the repo uses. That is one machine, a few runs and no tuning, so treat it as a rough guide, not a benchmark.
- **Throughput, bandwidth and storage** figures are **estimates** computed from the sizes. They are not measurements, and they are labeled that way.
- Anything I could not verify is marked **(unverified)**.

## Related files
- `/workspace/hc-vps/pq-audit-2026-12-03.md`: today's audit of the current chain.
- `/workspace/hc-vps/pq-hardening-directive-2026-12-03.md`: the hardening directive for coding agents on the current chain.

A note on the code base: the audit and these docs read `origin/main` at `ba21cfb`. The local checkout at `/workspace/blockchain-bot/repo` is on branch `fix/stale-ml-dsa-65-docs` (`7224029`). All code facts here were read with `git show ba21cfb:<path>` without changing the working tree.
