# Sources

Local copies of the primary documents are in `_sources/` (PDF plus a `pdftotext` version). Every size in this package was checked against these files on Dec 3, 2026 (PT).

## Standards and NIST documents
- **FIPS 205**, Stateless Hash-Based Digital Signature Standard (SLH-DSA), Aug 13, 2024. Table 2 has the parameter sets and sizes, and §11 the 2^64 signature limit. https://doi.org/10.6028/NIST.FIPS.205 (local `_sources/fips205.pdf`)
- **FIPS 204**, Module-Lattice-Based Digital Signature Standard (ML-DSA). Table 2 has the ML-DSA-87 sizes. https://doi.org/10.6028/NIST.FIPS.204 (local `_sources/fips204.pdf`)
- **FIPS 203**, Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM). https://doi.org/10.6028/NIST.FIPS.203
- **NIST SP 800-208**, Recommendation for Stateful Hash-Based Signature Schemes (LMS, HSS, XMSS, XMSS^MT). §8.1 covers the HSM, no-export and save-index-before-release requirements. https://doi.org/10.6028/NIST.SP.800-208 (local `_sources/sp800-208.pdf`)
- **NIST SP 800-230 ipd**, Additional SLH-DSA Parameter Sets for Limited-Signature Use Cases (Initial Public Draft, Apr 2026; comments closed June 2026). Table 1 has the "-24" sets. https://csrc.nist.gov/pubs/sp/800/230/ipd (local `_sources/sp800-230ipd.pdf`)
- **NIST IR 8547**, Transition to Post-Quantum Cryptography Standards (Oct 2026). It says the HQC FIPS is "under development" and that stateful HBS is "not intended for general use". https://doi.org/10.6028/NIST.IR.8547 (local `_sources/ir8547.pdf`)
- **NIST IR 8545**, Status Report on the Fourth Round of the NIST PQC Standardization Process (Mar 2025). It covers the HQC selection and the Classic McEliece deferral to ISO (§3.3). https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8545.pdf (local `_sources/ir8545.pdf`)
- **NIST PQC selected algorithms page.** HQC is listed as "FIPS coming soon". https://csrc.nist.gov/Projects/post-quantum-cryptography/post-quantum-cryptography-standardization/selected-algorithms
- **ISO/IEC 18033-2:2006/Amd 2:2026** (June 2026). It adds Classic McEliece, FrodoKEM and ML-KEM. https://www.iso.org/standard/86890.html

## RFCs and specifications
- **RFC 8391**, XMSS: eXtended Merkle Signature Scheme. §4.1.8 has the signature format, §4.2.3 XMSS^MT, and Table 3 the sizes and hash-call counts. https://www.rfc-editor.org/rfc/rfc8391 (local `_sources/rfc8391.txt`)
- **RFC 8554**, Leighton-Micali Hash-Based Signatures. Table 1 has the LM-OTS sizes, §5 the LMS format and §6 HSS. https://www.rfc-editor.org/rfc/rfc8554 (local `_sources/rfc8554.txt`)
- **SPHINCS+ round 3.1 specification.** §10, Tables 4–8 have cycle counts and sizes. https://sphincs.org/data/sphincs+-r3.1-specification.pdf (local `_sources/sphincs-r3.1.pdf`)
- **HQC-KEM for TLS 1.3**, draft-preussmattsson-tls-hqckem-03 (Oct 20, 2026). §3.1 has the sizes from the HQC spec of Oct 12, 2026; FIPS 207 is not yet published. https://datatracker.ietf.org/doc/html/draft-preussmattsson-tls-hqckem-03 (local `_sources/hqc-tls-draft-03.txt`)
- **Classic McEliece implementation guide** (Oct 23, 2022). Table 1 has the sizes. https://classic.mceliece.org/mceliece-impl-20221023.pdf. ISO status: https://classic.mceliece.org/iso.html. NIST status: https://classic.mceliece.org/nist.html
- **FrodoKEM preliminary standardization proposal** (Sep 29, 2025). Table A.5 has the sizes. https://frodokem.org/files/FrodoKEM_standard_proposal_20250929.pdf

## Research
- **CIRG**, "Initial Assessment of Anthropic's Findings on Lattice Cryptography", Nov 30, 2026. https://cirg.org/statements/1/
- **Drake, Khovratovich, Kudinov, Wagner**, "Hash-Based Multi-Signatures for Post-Quantum Ethereum", ePrint 2025/055. https://eprint.iacr.org/2025/055
- **"Technical Note: LeanSig for Post-Quantum Ethereum"**, ePrint 2025/1332. https://eprint.iacr.org/2025/1332

## News context (as cited in today's audit; not re-opened for this package)
- Joint statement on post-quantum cryptography (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle), Dec 2, 2026. https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
- NSA press release (nsa.gov, release 4662430) and the advisory "Immediate Actions to Push Toward Post-Quantum" (PP-26-4956, Dec 2026). The full citation is in `/workspace/hc-vps/pq-audit-2026-12-03.md`.

## Repo facts (read with `git show ba21cfb:<path>`, no working-tree changes)
- `src/core/block.rs`: `MAX_BLOCK_TX_BYTES = 3 MiB`, `MAX_BLOCK_TXS = 1,000`, `ValidatorVote`, `LastCommit`
- `src/core/transaction.rs`: `MAX_TX_BYTES = 128 KiB`
- `src/core/dual_signature.rs`: the ML-DSA + SLH-DSA primitive, "not wired" (issues #41 and #42)
- `src/crypto/sphincs.rs`, `sphincs256.rs`: SLH-DSA-SHAKE-128s and -256s via `fips205` 0.4.1
- `src/vm/precompiles.rs`: only `0x01`–`0x05`; `ecrecover` uses `k256`
- `config.mainnet.toml`: `max_validators = 75`
- `docs/LOAD_TEST.md`: 7,280 B ML-DSA-87 transfer, about 432 per block, about 215 tx/s at 2 s blocks

## Measurements made for this package
- `bench-scratch/`: SLH-DSA timings with `fips205` 0.4.1 on the shared box, Dec 3, 2026. Smoke test only. Output is in `bench-out.txt` (first run) and `bench-out-2.txt` (the run quoted in doc 02).
