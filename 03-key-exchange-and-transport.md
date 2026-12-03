# 03. Key exchange and node-to-node transport

## The problem in one sentence

Signatures prove *who* sent something. To also keep traffic between nodes *private*, two nodes need a shared secret key. **No standardized key exchange is built from hash functions alone.** So the network layer can't be "pure hash-based". We have to choose what to borrow.

**Key terms:**
- **KEM (Key Encapsulation Mechanism).** One side publishes a public key, the other side "encapsulates" a random secret to it, and both end up with the same secret.
- **AEAD (Authenticated Encryption with Associated Data).** The symmetric cipher that protects the actual traffic, like ChaCha20-Poly1305. Symmetric ciphers with 256-bit keys are only weakened by Grover, so they are fine.
- **Forward secrecy.** Stealing a node's long-term key later doesn't reveal past sessions. It needs fresh (ephemeral) keys per connection.

## First, how much does privacy matter here?

On a public blockchain, almost everything that crosses the P2P (peer-to-peer) network is **public anyway**: transactions, blocks and votes. A quantum attacker who later decrypts recorded P2P traffic learns mostly what was already on-chain. What they could learn:
- Which node first relayed a transaction. That can help de-anonymize a user's IP address.
- Validator network topology and timing.
- Anything private that nodes exchange off-chain. Today that is very little.

What matters much more is **authentication and integrity**: no one can impersonate a validator or alter messages. In Durithos-H, **authentication is done with hash-based signatures** (doc 02). The transport's per-message integrity uses the AEAD's MAC (Message Authentication Code), which is symmetric. So **the security-critical part of the transport is hash-based or symmetric no matter which KEM we pick.** The KEM only protects privacy.

This changes the stakes: picking a lattice KEM for privacy does **not** put funds or consensus back on lattices.

## The options

Sizes are in bytes. "ek" is the public (encapsulation) key and "ct" is the ciphertext.

| Option | Math family | Standard status (as of Dec 3, 2026) | ek | ct | Notes |
|---|---|---|---|---|---|
| **ML-KEM-1024** | Structured (module) lattice | **Final**, FIPS 203 (Aug 2024) | 1,568 | 1,568 | Already in the code. It is the same lattice family as the Anthropic finding, so it defeats "purity". |
| **X25519** | Elliptic curve | Classical | 32 | 32 | Broken by Shor's algorithm, but solid against classical attackers. Already in the code as the hybrid's second half. |
| **HQC-256** (HQC = Hamming Quasi-Cyclic) | Code-based (quasi-cyclic codes) | **Selected by NIST Mar 11, 2025. FIPS 207 is "under development", and no public draft exists yet** | 7,237 | 14,421 | Sizes are from the Oct 12, 2026 HQC specification as listed in an IETF draft, and **may change in FIPS 207** |
| **Classic McEliece** (mceliece6688128) | Code-based (binary Goppa codes) | **ISO/IEC 18033-2:2006/Amd 2:2026**, published June 2026. NIST deferred to ISO. | 1,044,992 | 208 | Very conservative (since 1978), but the public key is about 1 MB |
| **FrodoKEM-1344** | *Unstructured* lattice | ISO/IEC 18033-2 Amd 2:2026. Not a NIST standard. | 21,520 | 21,696 | CIRG says Anthropic's findings "strengthen the theoretical foundation" for unstructured lattices |
| **Pre-shared symmetric key (PSK)** | Symmetric and hash only | Common practice (for example WireGuard's optional PSK) | — | — | Pure. Needs an out-of-band setup per pair of nodes, so it only works for a known, small set like validators. |
| **Authenticated-only (no encryption)** | Hash-based signatures + MAC | — | — | — | Pure and simple. Exposes traffic metadata to any observer. |

Sources:
- HQC status: [NIST IR 8547 (Oct 2026)](https://doi.org/10.6028/NIST.IR.8547) says "A FIPS that specifies HQC-KEM is under development". The [NIST selected algorithms page](https://csrc.nist.gov/Projects/post-quantum-cryptography/post-quantum-cryptography-standardization/selected-algorithms) lists HQC as "FIPS coming soon".
- HQC sizes: [draft-preussmattsson-tls-hqckem-03](https://datatracker.ietf.org/doc/html/draft-preussmattsson-tls-hqckem-03) §3.1. Its editor's note says FIPS 207 "has not been published, not even as an Initial Public Draft".
- Classic McEliece sizes: the [Classic McEliece implementation guide, Table 1](https://classic.mceliece.org/mceliece-impl-20221023.pdf). ISO status: [classic.mceliece.org/iso.html](https://classic.mceliece.org/iso.html) and [ISO 86890](https://www.iso.org/standard/86890.html). NIST's deferral to ISO is described in [NIST IR 8545](https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8545.pdf), as quoted on [classic.mceliece.org/nist.html](https://classic.mceliece.org/nist.html).
- FrodoKEM sizes: the [FrodoKEM standard proposal (Sep 29, 2025), Table A.5](https://frodokem.org/files/FrodoKEM_standard_proposal_20250929.pdf).
- ML-KEM: [FIPS 203](https://doi.org/10.6028/NIST.FIPS.203). The 1,568-byte sizes are also recorded in today's audit.

### The options weighed

1. **ML-KEM only.** It is standard, small and fast, and already written. But it puts the network's privacy on the exact family Durithos-H is trying to avoid. It is acceptable only because the KEM guards privacy, not funds.
2. **HQC.** This is the natural "non-lattice" partner: NIST picked it *specifically* as a backup to ML-KEM. But it is not final, so its byte format may change. We can design for it now and switch it on later.
3. **Classic McEliece.** It is the most conservative choice. A 1 MB public key per connection is too heavy for *ephemeral* use. It could work as a **static** key per validator: publish it once, cache it, and only send the 208-byte ciphertext per connection. But static keys alone give no forward secrecy, so it would have to be combined with an ephemeral KEM. Keep it as a research option for the validator mesh.
4. **FrodoKEM.** It is lattice, but *unstructured*, and the new research points the other way for that family. It is about 20 KB per side per handshake, which is fine for long-lived P2P connections. But it is not a NIST standard, which matters for audits and procurement conversations.
5. **PSK.** It is truly hash-and-symmetric only. It adds real protection *on top of* any KEM: an attacker must break the KEM **and** learn the PSK. It works for validators who already coordinate. It doesn't work for the open network of public full nodes.
6. **Authenticated-only.** It is honest and pure, but it gives up privacy for everyone. I don't recommend it as the default.

## Recommendation

**v1 (launch):**
- **Key exchange:** keep the existing **hybrid ML-KEM-1024 + X25519** handshake (`src/network/handshake.rs`, version 3). Each new connection uses fresh keys and combines the two secrets with a KDF (Key Derivation Function), so the session stays private if *either* holds. The KDF is currently BLAKE3.
- **Authentication:** replace ML-DSA-87 in the handshake with the node's **hash-based** transport key. That is SLH-DSA-SHA2-128f, certified by the validator's cold identity key, following issue #42's separate-transport-key plan.
- **Validator mesh PSK (optional, recommended):** validators that agree to it mix a **pairwise pre-shared key** into the KDF, the same idea as WireGuard's PSK. Then validator-to-validator privacy holds even if both ML-KEM and X25519 fall. Public full nodes connect without a PSK.
- **Record layer:** keep ChaCha20-Poly1305 with 256-bit keys and the existing rekey interval.
- **Handshake suite id:** put a "KEM suite" byte in the handshake (doc 05), so new KEMs can be added without a flag day. This is needed because today's handshake has "no negotiation, no fallback".

**v2 (when FIPS 207 is final):**
- Add **HQC-256** as a third component: **ML-KEM-1024 + HQC-256 + X25519**, combined with one KDF. Then a lattice break *and* a code-based break *and* a Shor attack would all be needed to read traffic.
- The extra handshake cost is about 7.2 KB from the client and 14.4 KB from the server per connection, using the draft sizes (estimate). That is negligible for long-lived P2P connections.
- Track the IETF hybrid drafts for the exact combiner, but don't wait on them. Our handshake is our own protocol.

**Research:** static Classic McEliece keys for validators, as an alternative to the PSK when the validator set gets large enough that pairwise PSKs become painful.

### What to say publicly
"Validator and transaction signatures are hash-based. Node-to-node encryption uses a hybrid of post-quantum and classical key exchange." Don't call the network layer hash-based.

## Outside the chain: HTTPS for RPC and wallets

Public RPC endpoints and wallet HTTPS are ordinary TLS (Transport Layer Security). The current chain's hardening directive already covers moving the RPC proxy to hybrid post-quantum TLS key exchange (`/workspace/hc-vps/pq-hardening-directive-2026-12-03.md`). Durithos-H inherits that unchanged. Web certificates will stay classical until the web PKI (Public Key Infrastructure) moves. **Wallets should never trust RPC responses for anything that matters without checking signatures and proofs locally.** That habit matters more than the TLS algorithm.
