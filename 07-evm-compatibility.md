# 07. EVM compatibility

## Why `ecrecover` cannot exist on Durithos-H

`ecrecover` is Ethereum's precompile at address `0x01`. Given a message hash and an ECDSA signature on the secp256k1 curve, it *computes the signer's public key* and returns the address. Contracts use it for permits (gasless approvals), multisigs and "sign this message" logins.

There are two reasons it can't carry over:
1. **It is elliptic-curve math, which Shor's algorithm breaks.** Today's audit flags the current chain's live `ecrecover` (`src/vm/precompiles.rs`, `k256` 0.14.0) as the remaining Shor-exposed piece.
2. **Hash-based signatures have no "recovery".** You can't compute an SLH-DSA public key from a signature. Verification needs the public key as an input. (The key is only 32 to 64 bytes, so passing it in is cheap.)

So **Durithos-H ships with `0x01` disabled at genesis**.

### How "disabled" must behave (important)
If `0x01` simply returned empty output, Solidity's `ecrecover` would return `address(0)`. Some badly written contracts compare the result to an uninitialized `owner` that is also `address(0)`, which turns "signature check failed" into "anyone is the owner".

**Recommendation:** make a call to `0x01` **fail**: revert and consume the call's gas. Then Solidity code that checks call success reverts. Document this loudly for developers.

**How Solidity's `ecrecover` handles a failing precompile is unverified here.** Confirm with the current Solidity compiler and a test contract before genesis. If it can't be made to fail closed, deploy a "poison" behavior that returns a fixed, unspendable sentinel address instead of zero.

## What replaces it

### 1. A hash-based verify precompile

```
SLH_VERIFY  (address: next free precompile slot; the current chain notes 0x0b is free. Confirm before use)

input:  suite_id (2 B) ‖ pk_len (2 B) ‖ public_key ‖ ctx_len (1 B) ‖ ctx ‖ msg_len (4 B) ‖ msg ‖ signature
output: 32-byte word = 1 if valid, 0 if invalid; reverts on malformed input or an inactive suite
```

- It only verifies, never recovers.
- It checks the suite against the on-chain policy table (doc 05), so a retired suite stops working for contracts too.
- **Gas** should follow verify cost and input size. Using the box timings as a rough guide (doc 02), SLH-DSA-SHA2-128s verifies in about 0.25 ms and 256s in about 0.68 ms. For comparison, `ecrecover` costs 3,000 gas on Ethereum, which is well known but not re-checked for this doc. Set gas by **benchmarking on reference hardware**, not from this doc. Add a per-byte charge for the signature (7.9 to 30 KB of calldata).
- Optional: an `ML_DSA_VERIFY` precompile too, so contracts can check signatures from the current chain during migration (doc 08).

### 2. Native account abstraction

**Account abstraction** means an account's "who may spend" rule is code, not a fixed signature check. Durithos-H gets this almost for free, because transactions already carry an `Authorization` enum (doc 05):
- `Single`: the normal case. The node verifies the SLH-DSA signature natively, which is fastest.
- `Multisig`: a native M-of-N check, mixing suites (for example 2 SHA2-256s + 1 SHAKE-256s).
- `Contract`: the node calls the account's verifier contract (a `validate(tx_hash, proof)` function) with a gas cap. The contract can use `SLH_VERIFY`, time locks, spending limits or social recovery.

This covers what Ethereum does with ERC-4337 (smart accounts through an alt-mempool), but natively and without a separate bundler network. Exact design of the mempool rules for `Contract` accounts is an open question (doc 09). The verify step must have a strict gas cap so attackers can't make nodes do free work.

### 3. What breaks for existing Ethereum contracts

| Pattern | Works? | Replacement |
|---|---|---|
| ERC-20, ERC-721, DeFi math with no signatures | Yes | — |
| `ecrecover`-based permits (EIP-2612), meta-transactions | **No** | `SLH_VERIFY`-based permit with the public key passed in, or account abstraction |
| Gnosis-Safe-style multisig with ECDSA owners | **No** | Native `Multisig` authorization, or a Safe fork that calls `SLH_VERIFY` |
| "Sign-in with Ethereum" (EIP-4361) | **No** | A "sign-in with Durithos-H" message signed with SLH-DSA, with the suite id and public key included |
| ECDSA-based oracle signatures | **No** | Oracles sign with SLH-DSA, which is bigger. Prefer pushing data on-chain from an authorized account. |
| BN254/BLS12-381 pairing precompiles (zk verifiers) | Not present today: the current chain implements only `0x01`–`0x05` (`src/vm/precompiles.rs`) | Don't add them at genesis, because they are Shor-exposed. STARK verifiers (hash-based) are the quantum-conservative route. |
| RSA signature checks built on `modexp` (`0x05`) | They run, but they are Shor-exposed | Keep `modexp` (it's general math), but warn developers not to use it for RSA-based authentication |

### Developer message (draft)
"Durithos-H runs the EVM, but there's no elliptic-curve crypto. Don't use `ecrecover`. Verify signatures with `SLH_VERIFY` and pass in the public key, or use native multisig and contract accounts."
