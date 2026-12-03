# 05. Address and transaction format, plus crypto-agility

**Crypto-agility** means being able to swap one algorithm for another without restarting the chain or making people move funds in a panic. CIRG's Nov 30 statement recommends "designing agile systems so that individual schemes can be replaced quickly" ([CIRG](https://cirg.org/statements/1/)). This doc builds that in from genesis.

## 1. The suite id

Every public key and every signature carries a **2-byte suite id**. The suite id says exactly which algorithm and parameter set it uses. Today's chain uses a 1-byte algorithm tag and a flat enum (`CryptoAlgorithm` in `src/crypto/mod.rs`, where new variants must be appended so the bincode index doesn't change). Two bytes leave room for hybrids and future suites without bincode tricks.

Suggested registry (values are proposals):

| Suite id | Meaning | Status at genesis |
|---|---|---|
| `0x0101` | SLH-DSA-SHA2-128s | **Active** (user default) |
| `0x0102` | SLH-DSA-SHA2-128f | **Active** (validator hot keys) |
| `0x0103` | SLH-DSA-SHA2-192s | Active |
| `0x0105` | SLH-DSA-SHA2-256s | **Active** (treasury, identity keys) |
| `0x0111`–`0x0116` | The same six sets with SHAKE | Active (to mix into treasury multisigs) |
| `0x0121`–`0x0123` | SLH-DSA-*-{128,192,256}-24 (SP 800-230) | **Reserved.** Activate by governance once final. |
| `0x0201` | HSS/LMS SHA-256 W8, slot-synchronized (validators) | Reserved (v2) |
| `0x0202` | XMSS / XMSS^MT | Reserved |
| `0x0301` | Composite "AND": SLH-DSA + another family | Reserved, for when a non-lattice, non-hash family is standardized |
| `0x7Fxx` | Testnet-only experiments | Never valid on mainnet |
| `0xFFxx` | Reserved | — |

**Rules:**
- **Policy lives in chain state, not code.** A governance-controlled table says which suite ids are accepted *for which role* (account, validator, transport, treasury) and from which height. That replaces today's hard-coded `is_quantum_resistant()` list.
- **Retire with a grace period.** When a suite is retired, it first stops being accepted for *new* accounts. Then, after a grace period, it stops being accepted for *spending*. The existing `MigrateAlgorithm` governance (14-day minimum grace) already does this, so keep it and point it at suite ids.
- **Domain separation.** Every signed message starts with `chain_id ‖ genesis_hash ‖ suite_id ‖ purpose`, where purpose is something like `tx`, `vote` or `checkpoint`. SLH-DSA's context string (FIPS 205 §10.2.1) also carries the purpose. A signature made for one purpose can never be valid for another. The current chain already binds chain id and genesis, so this extends it.

## 2. Addresses

**Today:** `SHA3-256(tag_byte ‖ public_key)[12..32]`, which is 20 bytes (`Address::from_public_key`, `src/core/types.rs`). Today's audit notes that 160 bits gives about 2^80 Grover preimage cost: "fine for now, thinner margin".

**Durithos-H native address (proposal):**

```
address_v2 = SHA3-256( "Durithos-H/addr/v1" ‖ suite_id (2 B) ‖ public_key ) → 32 bytes
display    = bech32m-style string with a human-readable prefix and checksum (e.g. "drth1…")   ← prefix is a placeholder pending trademark
```

- **32 bytes** puts Grover preimage cost back around 2^128.
- The suite id is *inside* the hash, so the same public key bytes under two suites give two different addresses.
- **Accounts are keyed by address, not by public key,** so a holder can rotate keys without changing their address (see §4).
- Display format: bech32m (BIP-350) is a well-understood checksum format. If we use it, we can't use the "bc"/"tb" prefixes, and the prefix has to wait for the Durithos trademark decision.

**EVM alias (20 bytes):** the EVM only understands 20-byte addresses. Every native account gets a deterministic alias:

```
evm_alias = SHA3-256( "Durithos-H/evm-alias/v1" ‖ address_v2 )[12..32]
```

- The chain keeps a two-way map and **refuses to create an account whose alias collides** with an existing one.
- EVM contracts see the alias. Native transactions use the 32-byte address.
- This is the main "cost" of 32-byte addresses: one mapping table and some care in the RPC layer.
- The alternative is to keep 20-byte addresses everywhere for simplicity, and accept the thinner Grover margin, the same as Ethereum. That is an open decision; see doc 09.

## 3. Transaction format (proposal)

```
Transaction {
  version:       u8          // 2 for Durithos-H
  chain_id:      u64
  from:          [u8; 32]    // address_v2
  nonce:         u64
  kind:          enum { Transfer, Call, Deploy, Stake, Governance, RotateKey, ... }
  payload:       bytes
  gas_limit, max_fee, priority_fee: u64
  auth: Authorization
}

Authorization =
  | Single   { suite_id: u16, public_key: bytes, signature: bytes }
  | Multisig { policy_hash: [u8;32], signers: [ { index: u8, suite_id, public_key, signature } ], threshold: u8 }
  | Contract { verifier: evm_alias, proof: bytes }      // account abstraction, doc 07
```

Notes:
- **The public key rides in the transaction.** With SLH-DSA that costs only 32 to 64 bytes, compared with 2,592 bytes for ML-DSA-87 today. So there's no reason to save space with tricks like key recovery (which hash-based schemes can't do anyway).
- **The first spend reveals the public key,** as today. Until then, only the hash (the address) is public. That's a small extra defense layer.
- **Fees by bytes and by verify cost.** Charge gas per signature byte and per suite verify cost, so a 256s signature (about 30 KB) pays for its block space. The current chain already prices bytes via the base fee.
- **Size limit.** The current `MAX_TX_BYTES` is 128 KiB (131,072 bytes). Each SLH-DSA-256s signer adds about 29,860 bytes (signature, public key and index). A 3-of-5 treasury approval carries 3 signatures, about 90 KB, which fits. A 4-of-N approval, about 120 KB, still fits. A **5-of-N** approval, about 149 KB, does **not**. Either raise the limit for `Multisig` transactions, or have the treasury use a contract-based multisig that collects approvals over several transactions (doc 07). (These are estimates from FIPS 205 sizes.)

## 4. Key rotation (from genesis)

A `RotateKey` transaction changes the key that controls an address:

```
RotateKey { new_suite_id, new_public_key, effective_after_blocks }
  signed by the CURRENT key
```

- The address and balance stay the same. The account's "authorized key" field changes.
- An optional delay (`effective_after_blocks`) lets watchers notice a malicious rotation.
- Validators rotate their hot key the same way, signed by their cold identity key. This is needed anyway for stateful keys that run out of leaves (doc 02).
- Today's chain doesn't have per-holder rotation. The hardening directive lists it as a mainnet item. Durithos-H has it at genesis.

## 5. Adding a new algorithm later (the playbook)

1. Register a suite id (code release, inactive by default).
2. Ship it in a node release, with ACVP test vectors and fuzzing.
3. A governance vote activates it for chosen roles from height H.
4. Wallets offer `RotateKey` to the new suite.
5. Optionally, a later governance vote retires an old suite with a grace period.

The goal is **one release plus one governance vote**, with no hard fork and no new genesis.
