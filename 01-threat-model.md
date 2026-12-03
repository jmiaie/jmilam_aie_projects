# 01. Threat model and assumptions

This doc asks two questions in plain words. Who are we defending against, and what does "hash-based only" actually buy us?

## Key terms

- **Quantum computer (CRQC).** A *cryptographically relevant quantum computer* is one big and reliable enough to run attacks on real key sizes. None is publicly known to exist today.
- **Shor's algorithm.** A quantum algorithm that breaks RSA and elliptic-curve cryptography (ECDSA, Ed25519, X25519). This is why Bitcoin and Ethereum signatures are considered exposed in the long run.
- **Grover's algorithm.** A quantum search algorithm. Against a hash or a symmetric key it gives at most a square-root speedup. In practice that is less, because the work can't be split up well. So a 256-bit hash keeps roughly 128 bits of strength against it.
- **Lattice-based crypto.** Math built on "noisy" linear algebra problems. ML-DSA (FIPS 204) and ML-KEM (FIPS 203) use *structured* (module) lattices.
- **Hash-based signature.** A signature built only from a hash function, using one-time keys arranged in Merkle trees. Two families:
  - **Stateless:** SLH-DSA (FIPS 205, formerly SPHINCS+). You can sign as many times as you need.
  - **Stateful:** XMSS and LMS (SP 800-208, RFC 8391 and RFC 8554). You must never reuse a one-time key, so the signer has to remember where it is in the tree.
- **Harvest now, decrypt later.** Recording encrypted traffic today to decrypt it once a quantum computer exists.

## Who the attackers are

| Attacker | What they could do | In scope? |
|---|---|---|
| A future quantum attacker with a CRQC | Run Shor's algorithm (breaks ECC and RSA) and Grover's algorithm (weakens hashes a bit), plus any future quantum lattice attack | **Yes. This is the main reason the design exists.** |
| A classical attacker with a new math result | Find a classical attack on structured lattices. CIRG notes "recent classical, slightly subexponential-time attacks on structured lattices" ([CIRG](https://cirg.org/statements/1/), footnote 1). I have not reviewed those papers. | Yes |
| An attacker on the network | Drop, delay or reorder messages, and try to impersonate validators | Yes |
| A thief of keys or devices | Steal a seed, a validator key or a backup | Yes. Hash-based crypto doesn't help here, but key handling does (doc 06). |
| Bugs in our own code | Wrong checks, state reuse, parsing bugs | Yes. This is the most likely real-world failure for any chain. |
| A broken hash function (SHA-2 or SHA-3) | Break the one thing everything rests on | Out of scope as an assumption, but we hedge (see below) |

## Assumptions we rely on

1. **SHA-2 and SHA-3 (SHAKE) stay secure** in the ways FIPS 205 needs. Those are mainly second-preimage resistance and PRF (pseudorandom function) behavior, not full collision resistance in most places. A *second preimage* is a different input with the same hash as a given one. FIPS 205's security categories assume each key signs at most 2^64 messages. FIPS 205 says signing 10 billion messages a second would take "over 58 years" to reach that ([FIPS 205, §11 and footnote 22](https://doi.org/10.6028/NIST.FIPS.205)).
2. **Quantum attacks on hashes stay at Grover-level.** No quantum attack better than Grover is known against SHA-2 or SHA-3.
3. **Our implementations are correct.** This needs an external audit, the same as for the current chain.
4. **Stateful signers never reuse a one-time key.** This applies only if we use XMSS or LMS for validators. SP 800-208 treats it as the central risk (doc 02).
5. **Honest validators hold more than two thirds of stake.** This is the standard BFT (Byzantine Fault Tolerant) assumption, unchanged from today.

## What hash-based signatures get you

- **One assumption instead of two.** Today the chain's signatures depend on lattices *and* hashes, because ML-DSA uses hashes internally. A hash-based chain's signatures depend on hashes only. Every serious digital system already depends on hashes (Merkle roots, addresses, transaction ids), so we are not adding anything new to trust.
- **No exposure to the lattice research line.** If future work makes the Anthropic attack practical, or a classical lattice attack appears, Durithos-H signatures are unaffected.
- **No exposure to Shor's algorithm** for any signature that moves funds or finalizes blocks.
- **Mature, simple security arguments.** Hash-based signatures go back to Lamport (1979) and Merkle. Their security reduces to clearly stated properties of the hash function.
- **Small public keys.** SLH-DSA public keys are 32 to 64 bytes (FIPS 205, Table 2), compared with 2,592 bytes for ML-DSA-87 (FIPS 204). That makes accounts, validator sets and light-client headers cheaper.

## What it does NOT get you

Please read this part carefully. This is where marketing usually goes wrong.

1. **It does not make the whole chain "hash-only".** Encrypting node-to-node links needs a key exchange (a KEM, Key Encapsulation Mechanism). No standardized hash-only KEM exists. The network layer will use ML-KEM (lattice) or HQC or Classic McEliece (code-based), alongside X25519 (doc 03).
   - On a public chain, most of that traffic is public anyway (transactions and blocks), so the stakes are **privacy and metadata, not funds**.
   - Still, the claim must be "hash-based *signatures*", not "hash-based chain".
2. **It does not protect against stolen keys, phishing, bad wallets or smart-contract bugs.** Most real losses come from these.
3. **It does not remove the need for an audit.** Larger, more complex signing code (especially stateful XMSS or LMS) creates new ways to make mistakes.
4. **It is not free.** Signatures are 2 to 4 times bigger at higher security levels, or slower to sign. Consensus bandwidth and storage go up (doc 04).
5. **It does not stop Grover from shaving the margin of short values.** A 20-byte (160-bit) address has about 2^80 Grover preimage cost. That is why doc 05 moves native addresses to 32 bytes.
6. **It does not make EVM signature tricks work.** `ecrecover`-style "recover the signer from the signature" does not exist for hash-based schemes (doc 07).
7. **It doesn't make the chain safe against everything, forever.** Nothing does. The words to use are "built on conservative, hash-based NIST signatures", not absolutes.
8. **Stateful schemes add a new class of failure.** A validator that restores an old backup or runs two copies of its signer could reuse a one-time key. Doc 02 explains how we contain that.

## Security level choice (an open decision)

NIST defines five *security categories*. Category 1 means "at least as hard to break as finding an AES-128 key". Category 3 compares to AES-192, and category 5 to AES-256 ([FIPS 205, §11](https://doi.org/10.6028/NIST.FIPS.205)).

- The current chain runs ML-DSA-87, which is **category 5**. That follows CIRG's advice to "choose the highest security level each application can support". CIRG gives that advice mainly because lattice estimates carry uncertainty.
- For hash-based signatures, the uncertainty is much smaller. The gap between categories is about generic attacks (brute force, Grover), not about doubts in the math.
- **This package recommends category 1 (SLH-DSA-128s) as the default for everyday accounts.** It is close in cost to today's transactions. It also offers categories 3 and 5 per account, and **requires category 5 for treasury and governance**.
- This is a product decision for Jeff. If marketing must say "highest level everywhere", the default becomes 256s, at about 4 times the per-transaction bytes (doc 04).

## Hedges against a hash-function surprise

- **Two hash families are available.** FIPS 205 defines every parameter set with both SHA-2 and SHAKE (SHA-3). The suite id (doc 05) lets the chain switch from one to the other with a governance vote, without changing addresses' meaning.
- **Treasury multisigs can mix the two:** for example, an M-of-N where some keys use SHA2 suites and some use SHAKE suites.
- **Keep the crypto-agility machinery** (suite ids, key rotation transactions) from day one.
