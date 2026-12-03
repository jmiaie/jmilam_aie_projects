# 06. Wallet and key management

Goal: a normal person can back up one phrase on paper, restore on a new phone, and never lose funds to a "state" mistake.

## 1. Seed phrase and deterministic keys

**One seed, many keys:**

```
entropy (32 bytes from the OS random generator)
  → 24-word mnemonic (BIP-39 word list, for familiarity; BIP-39's checksum rules)
  → master_seed = SHAKE256("Durithos-H/seed/v1" ‖ mnemonic_entropy ‖ optional_passphrase_hash, 64 bytes)

For account i and suite s (n = 16, 24 or 32 bytes per FIPS 205):
  okm = SHAKE256("Durithos-H/slh-key/v1" ‖ master_seed ‖ s (2 B) ‖ i (4 B), 3n bytes)
  SK.seed = okm[0..n], SK.prf = okm[n..2n], PK.seed = okm[2n..3n]
  (SK, PK) = slh_keygen_internal(SK.seed, SK.prf, PK.seed)        ← FIPS 205 Algorithm 18
```

- FIPS 205 splits key generation into an outer function that draws random values (Algorithm 21) and an inner function that takes the three seeds (Algorithm 18, `slh_keygen_internal`). So a seed-based wallet can call the inner function with derived values. The `fips205` crate exposes this in its "internal" API (this crate API is **unverified**; check before building).
- **Compliance note.** FIPS 205 says the three seeds "shall be generated using an approved random bit generator". A KDF seeded from a mnemonic is a deterministic generator. If FIPS-style claims ever matter, use an approved DRBG (Deterministic Random Bit Generator, SP 800-90A) seeded from the mnemonic, and have the auditor confirm. A public chain wallet doesn't need FIPS validation, but say the right thing in docs.
- The passphrase (optional "25th word") goes through a slow, memory-hard hash such as Argon2id before mixing, so a stolen paper backup alone isn't enough to steal funds.

**What does NOT carry over from Bitcoin and Ethereum wallets:**
- **No public child-key derivation** (BIP-32 "xpub"). Elliptic-curve math lets you derive child *public* keys without the private key. Hash-based keys have no such structure. Each public key requires the seed to compute.
- So **watch-only wallets and payment processors can't derive new receive addresses on their own.** The wallet pre-exports a list, for example the next 1,000 addresses' public keys, or the merchant uses one address with memo fields.
- **Key generation time matters on phones.** SLH-DSA-SHA2-128s keygen took about 31 ms on the box (doc 02). The SHAKE versions took about 180 ms. On a phone it could be several times slower (**unverified**). Deriving 20 accounts at restore takes a few seconds at most (estimate).

## 2. Stateless by default, so restore is safe

User accounts use **SLH-DSA (stateless)**. Restoring the same seed on five devices and signing from all of them is **safe**, because there is no counter to get out of sync. This is the main reason doc 02 rejects XMSS and LMS for wallets.

**The one count to keep (future): the SP 800-230 "-24" sets.** If the chain later activates the limited-use sets (2^24 signatures per key), wallets must keep a **signature counter per key** and rotate to a fresh key long before the limit, for example at 2^20.
- The chain can help: the account nonce counts on-chain transactions, and the node can refuse spends from a "-24" key past a governance-set cap.
- Off-chain signatures (login messages, permits) also count, so the wallet counter must be the source of truth.
- Exceeding the limit lowers security gradually, which is better than a one-time-key reuse. But the draft says the limit must never be exceeded, so treat it as a hard rule.

## 3. Validator keys (where state does matter)

| Key | Type | Where it lives | Used for |
|---|---|---|---|
| **Identity key** | SLH-DSA-SHA2-256s | Offline, or an HSM, with a paper backup of its seed | Registering the validator, authorizing hot keys, rotation |
| **Hot (consensus) key, v1** | SLH-DSA-SHA2-128f | On the validator, or a remote signer | Votes, proposals, P2P authentication |
| **Hot key, v2 (research)** | HSS/LMS, slot-synchronized | Remote signer with a slashing-protection database | Votes and proposals, with 5 times smaller signatures |
| **Transport key** (optional split, issue #42) | SLH-DSA-SHA2-128f | On the validator | P2P handshake only |

**Rules for stateful hot keys (v2), if adopted.** These are adapted from SP 800-208 §8.1 for a public chain:
1. **Save before sending.** Write the new high-water mark (last slot signed) to durable storage *before* releasing any signature. SP 800-208 requires the same for its leaf index.
2. **Slot-tied leaves.** The leaf index is computed from the (height, round, vote type) slot, never from a free counter (doc 02).
3. **One signer process per key, ever.** Failover is "cold": the standby has the key but refuses to sign until an operator, or a lease with a timeout, hands over. The standby resumes from the *later* of its own high-water mark and the chain's latest commit.
4. **Never restore signer state from backup.** On restore, the signer reads the current chain height and starts strictly after it. Because leaves are slot-tied, skipping ahead wastes a few leaves but is safe.
5. **Rotate before exhaustion.** Alert at 80% of leaves used. Rotate the hot key via the identity key with `RotateKey` (doc 05).
6. **The remote signer refuses equivocation** (two different messages for the same slot), the same as slashing protection today.

**Treasury and governance keys:** SLH-DSA-256s, M-of-N, with keys held by different people on different devices, and at least one SHAKE-suite key in the set (hash diversity). Stateless keys mean ordinary backups and ceremony rehearsals are safe.

## 4. Key files and backups (carried over from the hardening directive)

The current chain's directive already asks for **encrypted key files and seed backup** in the wallet (`/workspace/hc-vps/pq-hardening-directive-2026-12-03.md`). Durithos-H uses the same design:
- Key files are encrypted with a passphrase-derived key (Argon2id), using an AEAD with 256-bit keys.
- File permissions are 0600. Refuse to load world-readable keys.
- Memory holding secrets is zeroized (the repo already uses `zeroize`).
- The CLI never prints private keys or seeds.

## 5. Hardware wallets (open question)

- SLH-DSA-128s signing on small chips will be **slow**. About 245 ms on a server CPU could mean tens of seconds on a microcontroller (**unverified**, needs measuring).
- The "f" sets sign faster but produce 17 KB signatures. That is fine to transmit but heavy for small screens and USB buffers.
- Recommend: ship **software wallets first**. Talk to hardware wallet vendors about SLH-DSA support before promising it. The SP 800-230 sets are designed for "sign-once, verify-many" and are slower to sign, so they don't fix this.
