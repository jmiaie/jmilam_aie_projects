# 02. Signature scheme design

This doc compares the two families of NIST-approved hash-based signatures. It then picks one for each job: user accounts, validators, and treasury and governance.

## How hash-based signatures work (one paragraph)

A **one-time signature** (OTS) key can safely sign exactly one message. Signing a second message with it leaks enough to let someone forge. Examples are Lamport, Winternitz, WOTS+ and LM-OTS. To sign many messages, you make many OTS keys and hash their public keys together into a **Merkle tree**. The tree's root becomes your public key. A signature is the OTS signature plus the "authentication path", which is the sibling hashes from that leaf up to the root.

- **Stateful schemes** (XMSS, LMS) use leaf 0, then leaf 1, then leaf 2, and so on. The signer must remember which leaf is next. That memory is the "state".
- **Stateless schemes** (SLH-DSA) use a huge tree of trees and pick a leaf pseudo-randomly from the message. The bottom layer uses a *few-time* signature called FORS (Forest Of Random Subsets), so an occasional repeat is safe. No state is needed. The cost is bigger signatures, or slower signing.

---

## Part A: SLH-DSA (FIPS 205), the stateless option

Source for every size below: [FIPS 205, Table 2](https://doi.org/10.6028/NIST.FIPS.205) (local copy `_sources/fips205.txt`, around line 2243). The private key is 4n bytes, twice the public key (FIPS 205 §3.1, key checks). Each parameter set exists in a SHA2 and a SHAKE version with identical sizes.

| Parameter set | NIST category | n (bytes) | Public key | Private key | Signature |
|---|---|---|---|---|---|
| SLH-DSA-{SHA2,SHAKE}-128s | 1 | 16 | 32 B | 64 B | **7,856 B** |
| SLH-DSA-{SHA2,SHAKE}-128f | 1 | 16 | 32 B | 64 B | 17,088 B |
| SLH-DSA-{SHA2,SHAKE}-192s | 3 | 24 | 48 B | 96 B | 16,224 B |
| SLH-DSA-{SHA2,SHAKE}-192f | 3 | 24 | 48 B | 96 B | 35,664 B |
| SLH-DSA-{SHA2,SHAKE}-256s | 5 | 32 | 64 B | 128 B | 29,792 B |
| SLH-DSA-{SHA2,SHAKE}-256f | 5 | 32 | 64 B | 128 B | 49,856 B |

"s" means **small** (smaller signatures, slower signing). "f" means **fast** (faster signing, bigger signatures). Each key is rated for up to 2^64 signatures.

For comparison, the current chain's **ML-DSA-87** has a 2,592 B public key, a 4,627 B signature and a 4,896 B private key ([FIPS 204, Table 2](https://doi.org/10.6028/NIST.FIPS.204), local `_sources/fips204.txt` line 1110).

### Speed: two sources

**Source 1: SPHINCS+ round 3.1 specification, Table 6 (SHA2, "simple", AVX2).** These are cycle counts on a 3.1 GHz Intel Xeon E3-1220 (Haswell), single core ([SPHINCS+ r3.1 spec, §10](https://sphincs.org/data/sphincs+-r3.1-specification.pdf), local `_sources/sphincs-r3.1.txt` around line 2911). The ms columns are my conversion at 3.1 GHz. FIPS 205 is derived from the SPHINCS+ "simple" variants with some changes (for example, SHA2 categories 3 and 5 use SHA-512 in places). So treat these as close, not exact, for FIPS 205.

| SPHINCS+-SHA2 (simple, AVX2) | Sign (cycles) | Sign ≈ ms | Verify (cycles) | Verify ≈ ms |
|---|---|---|---|---|
| 128s | 644,740,090 | ~208 | 861,478 | ~0.28 |
| 128f | 33,651,546 | ~10.9 | 2,150,290 | ~0.69 |
| 192s | 1,246,378,060 | ~402 | 1,444,030 | ~0.47 |
| 192f | 55,320,742 | ~17.8 | 3,492,210 | ~1.13 |
| 256s | 1,025,721,040 | ~331 | 1,986,974 | ~0.64 |
| 256f | 109,104,452 | ~35.2 | 3,559,052 | ~1.15 |

**Source 2: my smoke test on the shared box today (Dec 3, 2026).** I used the **same `fips205` 0.4.1 crate** the repo uses, release build, on an Intel Xeon with 8 vCPUs and SHA-NI hardware hashing, on a shared and busy machine. Each figure is the average of 3 to 10 signs and 30 to 50 verifies. The program is `bench-scratch/src/main.rs` and the output is `bench-scratch/bench-out-2.txt`. **This is a rough guide, not a benchmark.** It also cross-checks the sizes: the crate's outputs match FIPS 205 Table 2 exactly.

| Parameter set | Keygen ms | Sign ms | Verify ms |
|---|---|---|---|
| SLH-DSA-SHA2-128s | 31 | **245** | **0.25** |
| SLH-DSA-SHA2-128f | 0.5 | **12** | **0.69** |
| SLH-DSA-SHA2-192s | 51 | 560 | 0.48 |
| SLH-DSA-SHA2-192f | 0.8 | 24 | 1.26 |
| SLH-DSA-SHA2-256s | 33 | 496 | 0.68 |
| SLH-DSA-SHA2-256f | 1.9 | 46 | 1.24 |
| SLH-DSA-SHAKE-128s | 181 | 1,409 | 1.33 |
| SLH-DSA-SHAKE-128f | 2.9 | 68 | 3.96 |
| SLH-DSA-SHAKE-192s | 258 | 2,322 | 1.85 |
| SLH-DSA-SHAKE-256s | 167 | 2,055 | 2.71 |
| SLH-DSA-SHAKE-256f | 11 | 217 | 5.81 |

For reference, a smoke run of ML-DSA-87 on the same box measured verify ≈ 93 µs and sign ≈ 162 µs (`/workspace/hc-vps/deploy/qh-preteardown-DEC4.md`, test 1). So **SLH-DSA verifies about 3 to 8 times slower and signs about 75 to 1,500 times slower** than ML-DSA-87 on this machine. Verification still sits well under a millisecond for the SHA2 "s" sets.

**What this tells us:**
1. **Use the SHA2 versions** on servers. On CPUs with SHA hardware they were about 5 times faster than the SHAKE versions in this crate. The current repo uses the SHAKE versions (`src/crypto/sphincs.rs`, `sphincs256.rs`). Changing that is a one-line decision per suite. (Phones and hardware wallets may differ. Measure there before deciding for wallets.)
2. **"s" sets are fine for people, too slow for votes.** A quarter-second signature is unnoticeable when you press "send". It is too slow for a validator that must sign two votes inside a roughly 2-second block.
3. **Verification is cheap enough for blocks.** About 400 transactions of 128s cost about 0.1 s of one core at 0.25 ms each, and that spreads across cores (estimate).

### Newer, smaller sets (watch, don't build on yet)

NIST SP 800-230 is an **Initial Public Draft** from April 2026. Its comment period closed in June 2026. It defines SLH-DSA sets limited to **2^24 signatures per key**, in exchange for smaller signatures ([CSRC SP 800-230 ipd](https://csrc.nist.gov/pubs/sp/800/230/ipd), local `_sources/sp800-230ipd.txt`, Table 1):

| Set (draft) | Category | Public key | Signature |
|---|---|---|---|
| SLH-DSA-{SHA2,SHAKE}-128-24 | 1 | 32 B | 3,856 B |
| SLH-DSA-{SHA2,SHAKE}-192-24 | 3 | 48 B | 7,752 B |
| SLH-DSA-{SHA2,SHAKE}-256-24 | 5 | 64 B | 14,944 B |

The draft says signing is "relatively slower" and the sets are "not approved for general-purpose use". 2^24 is about 16.8 million signatures, which is more than most people will ever sign from one account. So this is a strong **future candidate for user accounts**: it would roughly halve transaction size versus 128s, and halve again at category 5. But it needs a per-key signature counter in the wallet, and the draft can still change. **Plan for it with a suite id; do not ship it until it is final.**

---

## Part B: XMSS and LMS (SP 800-208), the stateful option

Sources:
- [RFC 8391 (XMSS)](https://www.rfc-editor.org/rfc/rfc8391)
- [RFC 8554 (LMS/HSS)](https://www.rfc-editor.org/rfc/rfc8554)
- [NIST SP 800-208](https://doi.org/10.6028/NIST.SP.800-208), which approves profiles of both and adds 192-bit-output parameter sets with SHA-256/192 and SHAKE256.

Size formulas from the RFCs:
- **LM-OTS signature** = 4 + n·(p+1) bytes (RFC 8554 §4).
- **LMS signature** = 4 + LM-OTS signature + 4 + h·m bytes. The LMS public key is 24 + m = **56 bytes** for m = 32 (RFC 8554 §5).
- **HSS signature with L levels** = 4 + (L−1)·(LMS signature + LMS public key) + LMS signature.
- **XMSS signature** = 4 + n + (len + h)·n bytes. The public key is OID + root + SEED = 4 + 2n = **68 bytes** (RFC 8391 §4.1.7 and §4.1.8).
- **XMSS^MT signature** = ceil(h/8) + n + (h + d·len)·n bytes (RFC 8391 §4.2.3).

| Scheme and parameters (n = 32, SHA-256) | Max signatures per key | Signature | Source |
|---|---|---|---|
| LMS_SHA256_M32_H20 + LMOTS_SHA256_N32_W4 (p = 67) | 2^20 ≈ 1.05 M | 2,828 B | computed from RFC 8554 Table 1 (W4: 2,180 B OTS) |
| LMS_SHA256_M32_H20 + LMOTS_SHA256_N32_W8 (p = 34) | 2^20 | 1,772 B | computed (W8: 1,124 B OTS) |
| LMS_SHA256_M32_H25 + W8 | 2^25 ≈ 33.6 M | 1,932 B | computed |
| HSS, 2 levels, H15/H15, W8 | 2^30 ≈ 1.07 billion | 3,284 B | computed |
| XMSS-SHA2_10_256 | 2^10 | 2,500 B | RFC 8391 Table 3 |
| XMSS-SHA2_16_256 | 2^16 | 2,692 B | RFC 8391 Table 3 |
| XMSS-SHA2_20_256 | 2^20 | 2,820 B | RFC 8391 Table 3 |
| XMSS^MT-SHA2_40/2_256 | 2^40 | 5,605 B | computed from RFC 8391 §4.2.3 |
| XMSS^MT-SHA2_60/3_256 | 2^60 | 8,392 B | computed |

**Speed.** RFC 8391 Table 3 counts hash calls with the BDS traversal algorithm. XMSS-SHA2_20_256 takes about 11,455 calls to sign and 1,159 to verify. Key generation takes about 1.27 billion calls, because it builds the whole tree. That is microseconds per signature and verify, but **key generation for large trees is slow**. Multi-tree designs (HSS, XMSS^MT) fix this by building small sub-trees as needed. I did not benchmark XMSS or LMS.

### The state problem, in plain words

If a stateful signer ever uses the same leaf twice for two different messages, an attacker can combine the two signatures to forge new ones for that leaf. NIST takes this seriously:
- SP 800-208 §8.1 says key generation and signing "shall only be validated for use within hardware cryptographic modules" at FIPS 140 Level 3 or higher.
- The module "shall not allow for the export of private keying material".
- The module must store the incremented leaf index "in nonvolatile storage before exporting a signature value".
- NIST IR 8547 (October 2026) adds that stateful schemes "are not intended for general use but may be useful for applications like software and firmware signing" ([NIST IR 8547](https://doi.org/10.6028/NIST.IR.8547)).

How state goes wrong in practice:

| Failure | Wallets | Validators |
|---|---|---|
| Restore from an old backup | The wallet reuses leaves it already spent. **Very likely**, because people restore phones. | The validator restores a VM snapshot and re-signs from an old index. |
| Two copies running | Same seed on a phone and a laptop | An active-active failover, or a "hot spare" left running |
| Crash between signing and saving the index | Possible | Possible, under load |
| Cloud disk or VM cloning | Rare | Common in ops |
| Can the chain detect it? | No. Off-chain signatures are invisible. | Partly. Two votes for the same slot are visible as equivocation. |

### Conclusion for stateful schemes
- **Not for user wallets.** The backup and multi-device problem is too common, and the failure is silent theft.
- **Not for treasury or governance** in v1. Multisig ceremonies, backups and staff turnover clash with "never export, never restore".
- **Possible for validators, with a trick (research track, v2).** Tie the leaf index to the consensus slot instead of a counter. See below.
- **Good for signing node software releases.** That is exactly what SP 800-208 was written for. An HSM (Hardware Security Module) holding an LMS/HSS key signs release binaries a few times a year.

### Validator trick: slot-synchronized leaf indices (research, needs review)

Validators already must never sign two different votes for the same height, round and vote type. Doing so is *equivocation*, and the chain slashes it. If the leaf index is a fixed function of the slot, for example

```
leaf = height × K + round_slot × 2 + vote_type      (K leaves reserved per height)
```

then an honest validator **never reuses a leaf**, because it never signs twice in one slot. A validator that does reuse a leaf has, by definition, equivocated, and that is already slashable and visible on-chain. Any forgery an attacker could build from the two signatures only works for that same slot. This is the idea behind "synchronized" hash-based signatures proposed for Ethereum's consensus. There, the signing "epoch" is the slot ([Drake, Khovratovich, Kudinov and Wagner, ePrint 2025/055](https://eprint.iacr.org/2025/055); [LeanSig, ePrint 2025/1332](https://eprint.iacr.org/2025/1332)).

What it needs:
- **A cap on rounds per height.** For example, at most 4 rounds before a forced timeout path, so that K = 8 leaves per height. The current BFT code would need a rule for what happens past the cap. This is an open question.
- **A big enough tree.** HSS with 2 levels of H15 gives 2^30 leaves. At K = 8 leaves per height and 2-second heights, that lasts 2^30 / 8 × 2 s ≈ 268 million seconds, **about 8.5 years** (estimate). Then the validator rotates keys.
- **A local high-water mark anyway** (belt and braces). The signer refuses any slot at or below the last one it signed, saved to disk before releasing the signature, like Ethereum's slashing-protection database.
- **Not a NIST-validated configuration.** SP 800-208's rules are for FIPS validation of HSMs. A public chain doesn't need FIPS validation, but this is our own construction and **needs expert review**.

---

## Part C: who uses what

| Role | v1 choice | Why | Signature bytes |
|---|---|---|---|
| **User accounts (default)** | **SLH-DSA-SHA2-128s** | Stateless, so backups and multiple devices are safe. Its 32-byte public key means a transfer is about 7.9 KB, close to today's 7.3 KB. A quarter-second signing time is fine for humans. | 7,856 |
| User accounts (opt-in) | SLH-DSA-SHA2-192s or -256s | For large balances and long-term holders. The wallet suggests this above a threshold. | 16,224 or 29,792 |
| Future user default | SLH-DSA-*-128-24 (SP 800-230) | About half the bytes. Ship only once SP 800-230 is final, with a wallet counter. | 3,856 (draft) |
| **Validator votes and proposals (v1)** | **SLH-DSA-SHA2-128f** | Stateless (no failover risk), signs in about 12 ms, verifies in about 0.7 ms. The cost is bigger votes (doc 04). | 17,088 |
| Validator votes (v2, research) | HSS/LMS (SHA-256, W8) with slot-synchronized leaves | About 5 times smaller votes than 128f. Needs a round cap and an expert review. | about 3,284 |
| Validator identity and rotation key | SLH-DSA-SHA2-256s, kept cold | Rarely used. It authorizes the validator's hot key and signs key rotations. | 29,792 |
| **Treasury, team vesting, governance** | **SLH-DSA-256s in an M-of-N multisig**, mixing SHA2 and SHAKE keys | Category 5, stateless, and safe with backups. Mixing hash families hedges a hash surprise. Signing is rare, so 0.5 to 2 seconds is fine. | 29,792 each |
| Node software releases | LMS/HSS in an HSM (SP 800-208) | The textbook use case for stateful keys | about 1.8 to 3.3 K |
| P2P handshake authentication | Same key type as the validator hot key (128f), or a separate transport key certified by the identity key | Follows issue #42's plan to separate the transport key | 17,088 |

### Implementation notes
- Use **"pure" SLH-DSA with a context string** for domain separation (FIPS 205 §10.2.1), for example `"Durithos-H/tx/v1"` or `"Durithos-H/vote/v1"`. Don't use the pre-hash variant (HashSLH-DSA) for transactions. Transactions are small, and pure mode is simpler to reason about.
- Use **hedged (randomized) signing**, which FIPS 205 §9.2 calls "the default" and which the repo already uses. It is safer against fault and side-channel attacks than deterministic signing.
- Keep the `fips205` crate, or move to a second independent implementation for cross-checking. In either case, run the NIST ACVP (Automated Cryptographic Validation Protocol) test vectors in CI.
