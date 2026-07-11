<!-- desc: API reference for stdlib::crypto — SHA-2/SHA-1 and HMAC hashing, HKDF, the OS CSPRNG, ChaCha20-Poly1305 / AES-GCM AEAD, X25519 key exchange, P-256 ECDSA signatures, and X.509/ASN.1/PEM. Every primitive is a constant-time, pure-Glide kernel with no OpenSSL. -->

# Cryptography

`stdlib::crypto` is Glide's cryptography suite: hashes, message authentication,
key derivation, an operating-system CSPRNG, authenticated encryption, elliptic-curve
key exchange and signatures, and enough X.509 / ASN.1 to parse and mint
certificates. It is **pure Glide** — there is no OpenSSL, no libsodium, no BoringSSL
anywhere in the toolchain. Each primitive is a small, hand-written **constant-time C
kernel** compiled into your program, and every one is gated in CI against its
published test vectors (RFC examples, the NIST CAVP suite, and Google's Wycheproof
corpus). What ships is what those vectors accept.

> [!learn]
> The shape of `stdlib::crypto`: which algorithm lives in which submodule, and the
> one convention that ties them together — **every input and output is a byte string**
> (a Glide `string` treated as opaque bytes, exactly as in
> [Encoding](/book/27-encoding)). You'll hash and HMAC, stretch a secret with HKDF,
> pull real entropy from the OS CSPRNG, seal a message with an AEAD, agree on a shared
> secret with X25519, sign and verify with P-256 ECDSA, and mint a self-signed
> certificate — then see why "don't roll your own crypto" still applies even when the
> primitive is right there.

## The module map

The suite is one top-level module plus a family of submodules. Import only what you
use; each `## ` section below names its import line.

| Import | Provides |
| --- | --- |
| `stdlib::crypto` | `sha256`, `sha256_hex`, `sha1`, `sha1_hex`, `hmac_sha256`, `hmac_sha256_hex` |
| `stdlib::crypto::sha512` | `sha512`/`sha384` (+`_hex`), `hmac_sha512`, `hmac_sha384` |
| `stdlib::crypto::hkdf` | `hkdf`, `hkdf_extract`, `hkdf_expand` (HKDF-SHA-256) |
| `stdlib::crypto::csprng` | `random_bytes`, `random_u64` (OS entropy) |
| `stdlib::crypto::chacha20poly1305` | `aead_encrypt`, `aead_decrypt` (RFC 8439) |
| `stdlib::crypto::aes_gcm` | `aes_gcm_encrypt`, `aes_gcm_decrypt`, `aes_ecb_block` |
| `stdlib::crypto::x25519` | `x25519`, `x25519_base`, `x25519_generate` |
| `stdlib::crypto::p256` | `p256_generate`/`p256_pubkey`/`p256_ecdh`, `ecdsa_sign`/`ecdsa_verify` |
| `stdlib::crypto::p384` | `p384_pubkey`, `p384_ecdh`, `ecdsa_p384_verify` |
| `stdlib::crypto::rsa` | `rsa_pkcs1_sign`/`_verify`, `rsa_pss_sign`/`_verify` |
| `stdlib::crypto::asn1` | DER reader/writer (`der_read`, `der_seq`, `der_oid_encode`, …) |
| `stdlib::crypto::pem` | `pem_decode`, `pem_certificates` |
| `stdlib::crypto::x509` | `cert_parse`, `cert_verify_signature`, `verify_chain`, `load_system_roots` |
| `stdlib::crypto::x509_gen` | `generate_self_signed` (self-signed P-256 certs) |

> [!note]
> Everything here operates on **bytes carried in a `string`**. Keys, nonces, digests,
> ciphertext and signatures are all `string` values holding raw bytes — not text.
> They are binary-safe (embedded NULs and non-UTF-8 bytes are fine), and you move
> between raw bytes and printable text with `hex_encode` / `b64_encode` from
> [Encoding](/book/27-encoding).

## Hashing & HMAC

The hash family covers SHA-256 and SHA-1 (in `stdlib::crypto`) and SHA-512 / SHA-384
(in `stdlib::crypto::sha512`), each with a keyed **HMAC** companion (RFC 2104). Every
algorithm comes in two flavours: a **raw** variant returning the digest as packed
bytes, and a **`_hex`** variant returning lowercase hex. They hash identical bytes, so
`hex_encode(sha256(x))` always equals `sha256_hex(x)`.

| Function | Signature | Output |
| --- | --- | --- |
| `sha256` / `sha256_hex` | `pub fn sha256(data: string) -> string` | 32 bytes / 64 hex chars |
| `sha1` / `sha1_hex` | `pub fn sha1(data: string) -> string` | 20 bytes / 40 hex chars |
| `sha512` / `sha512_hex` | `pub fn sha512(data: string) -> string` | 64 bytes / 128 hex chars |
| `sha384` / `sha384_hex` | `pub fn sha384(data: string) -> string` | 48 bytes / 96 hex chars |
| `hmac_sha256` / `hmac_sha256_hex` | `pub fn hmac_sha256(key: string, msg: string) -> string` | 32 bytes / 64 hex chars |
| `hmac_sha512` | `pub fn hmac_sha512(key: string, msg: string) -> string` | 64 bytes |
| `hmac_sha384` | `pub fn hmac_sha384(key: string, msg: string) -> string` | 48 bytes |

All of these are **binary-safe**: the full byte length is hashed (embedded NULs
included), and the raw digest comes back intact.

```glide
import stdlib::crypto::*;
import stdlib::crypto::sha512::*;
import stdlib::hex::*;

fn main() -> i32 {
    // SHA-256, hex and raw (raw -> hex equals the _hex variant).
    println!(sha256_hex("abc"));
    // ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
    println!(hex_encode(sha256("abc")));   // same 64 hex chars

    // SHA-512 / SHA-384.
    println!(sha512_hex("abc"));
    // ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a...
    println!(sha384_hex("abc"));
    // cb00753f45a35e8bb5a03d699ac65007272c32ab0eded1631a8b605a43ff5bed...

    // Keyed authentication: HMAC-SHA-256.
    println!(hmac_sha256_hex(
        "key", "The quick brown fox jumps over the lazy dog"));
    // f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
    return 0;
}
```

Known reference digests (these are the CI-gated vectors):

| Call | Result |
| --- | --- |
| `sha256_hex("abc")` | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` |
| `sha1_hex("abc")` | `a9993e364706816aba3e25717850c26c9cd0d89d` |
| `sha512_hex("abc")` | `ddaf35a1…54ca49f` (128 hex chars) |
| `sha384_hex("abc")` | `cb00753f…34c825a7` (96 hex chars) |
| `hmac_sha256_hex("key", "The quick brown fox jumps over the lazy dog")` | `f7bc83f4…2d1a3cd8` |

> [!mistake]
> **SHA-1 is cryptographically broken** (practical collisions since 2017). Use it
> *only* where a legacy protocol mandates it — notably the RFC 6455 WebSocket accept
> hash (see [Encoding](/book/27-encoding)). For anything security-sensitive, reach for
> SHA-256 or SHA-512.

> [!tip]
> To verify a MAC, **compare in constant time** — never with `==` or `.eq()` on the
> hex strings, which short-circuit on the first differing byte and leak timing.
> The verifying primitives here (AEAD tag check, ECDSA/RSA verify) already do the
> constant-time comparison internally; that's the whole point of using them instead
> of hand-rolling a "hash and compare" check.

## HKDF — key derivation

`stdlib::crypto::hkdf` is HKDF over SHA-256 (RFC 5869): the standard way to turn one
high-entropy secret — a Diffie-Hellman shared secret, a master key — into one or
several independent, fixed-length keys. It is the key-schedule backbone that TLS 1.3
is built on (see [TLS & secure networking](/book/33-tls-and-secure-networking)).

| Function | Signature | Role |
| --- | --- | --- |
| `hkdf_extract` | `pub fn hkdf_extract(salt: string, ikm: string) -> string` | Extract a 32-byte pseudorandom key (PRK) from input keying material. |
| `hkdf_expand` | `pub fn hkdf_expand(prk: string, info: string, length: i32) -> !string` | Expand a PRK into `length` bytes bound to a context label `info`. |
| `hkdf` | `pub fn hkdf(salt: string, ikm: string, info: string, length: i32) -> !string` | One-shot extract-then-expand. |

`length` may be up to `255 * 32 = 8160` bytes; asking for more is an `err`. The
`info` label domain-separates outputs: the same PRK with different labels yields
unrelated keys.

```glide
import stdlib::crypto::hkdf::*;
import stdlib::crypto::csprng::*;

fn main() -> !i32 {
    let ikm: string = random_bytes(32)?;   // e.g. an X25519 shared secret
    let salt: string = "protocol v1 salt";

    // One-shot: derive a single 32-byte key.
    let key: string = hkdf(salt, ikm, "app v1 encryption", 32)?;
    println!(key.len());                    // 32

    // Or split the steps: one PRK, several labelled sub-keys.
    let prk: string = hkdf_extract(salt, ikm);
    let enc_key: string = hkdf_expand(prk, "encrypt", 32)?;
    let mac_key: string = hkdf_expand(prk, "authenticate", 32)?;
    println!(enc_key.eq(mac_key));          // false — labels separate the keys
    return ok(0);
}
```

> [!note]
> HKDF is a *deterministic* function of `(salt, ikm, info, length)` — the same
> inputs always give the same output. That is what makes both ends of a handshake
> derive an identical key. It is **not** a password hash: for storing user passwords
> use a slow, memory-hard KDF (Argon2/scrypt/bcrypt), which the stdlib does not
> currently ship. HKDF assumes its input is already high-entropy.

## CSPRNG — real randomness

`stdlib::crypto::csprng` is the one primitive that *cannot* be pure Glide: it must ask
the kernel. `random_bytes` and `random_u64` draw from the operating system's CSPRNG
— `getrandom(2)` on Linux (with a `/dev/urandom` fallback), `getentropy(3)` on
macOS/BSD, `BCryptGenRandom` on Windows. Every key, nonce, and blinding value in the
rest of the suite ultimately comes from here.

| Function | Signature | Description |
| --- | --- | --- |
| `random_bytes` | `pub fn random_bytes(n: i32) -> !string` | `n` cryptographically-secure bytes, binary-safe. |
| `random_u64` | `pub fn random_u64() -> !u64` | A single secure `u64`. |

Both return a `!` result and **err on entropy failure** rather than ever handing back
predictable bytes — weak randomness is a silent catastrophe, so the failure is made
loud.

```glide
import stdlib::crypto::csprng::*;
import stdlib::hex::*;

fn main() -> !i32 {
    let key: string = random_bytes(32)?;    // a 256-bit key
    let nonce: string = random_bytes(12)?;  // a 96-bit AEAD nonce
    println!(key.len());                    // 32
    println!(hex_encode(nonce).len());      // 24 hex chars

    let token: u64 = random_u64()?;
    println!(token != token - 1);           // true (just proves it returned)
    return ok(0);
}
```

> [!mistake]
> This is the **only** RNG you may use for anything security-sensitive — keys,
> nonces, tokens, salts, IVs. The general-purpose generators in
> [Random](/book/26-random) are fast and seedable and perfect for simulations and
> shuffling, but they are **not** cryptographically secure. Never derive a key or a
> nonce from them.

## Authenticated encryption (AEAD)

To *encrypt* a message you want an **AEAD**: it encrypts and authenticates in one
step, so a tampered ciphertext fails to decrypt instead of yielding garbage. Glide
ships two, with matching shapes:

- **`stdlib::crypto::chacha20poly1305`** — ChaCha20-Poly1305 (RFC 8439). 32-byte key,
  12-byte nonce. The default choice; fast in pure software.
- **`stdlib::crypto::aes_gcm`** — AES-128/256-GCM. 16- or 32-byte key, 12-byte nonce.
  Reach for it when a peer or standard requires AES.

| Function | Signature |
| --- | --- |
| `aead_encrypt` | `pub fn aead_encrypt(key: string, nonce: string, plaintext: string, aad: string) -> !string` |
| `aead_decrypt` | `pub fn aead_decrypt(key: string, nonce: string, ciphertext: string, aad: string) -> !string` |
| `aes_gcm_encrypt` | `pub fn aes_gcm_encrypt(key: string, nonce: string, plaintext: string, aad: string) -> !string` |
| `aes_gcm_decrypt` | `pub fn aes_gcm_decrypt(key: string, nonce: string, ciphertext: string, aad: string) -> !string` |

Encryption returns `ciphertext || 16-byte tag` (so the output is 16 bytes longer than
the plaintext). Decryption verifies the tag in constant time and, if it doesn't match,
returns an `err` **without revealing any plaintext**. The `aad` (additional
authenticated data) is authenticated but not encrypted — use it for headers that must
travel in the clear yet stay tamper-evident. Pass `""` if you have none.

```glide
import stdlib::crypto::chacha20poly1305::*;
import stdlib::crypto::csprng::*;

fn main() -> !i32 {
    let key: string = random_bytes(32)?;
    let nonce: string = random_bytes(12)?;

    let sealed: string = aead_encrypt(key, nonce, "attack at dawn", "v1")?;
    println!(sealed.len());          // 30  = 14 plaintext + 16 tag

    let opened: string = aead_decrypt(key, nonce, sealed, "v1")?;
    println!(opened);                // attack at dawn

    // Any tampering — here, a different aad — fails the tag check.
    let bad: !string = aead_decrypt(key, nonce, sealed, "v2");
    println!(bad.is_ok());           // false
    if !bad.is_ok() { println!(bad.unwrap_err()); }
    // chacha20poly1305: authentication failed
    return ok(0);
}
```

> [!warn]
> **Never reuse a (key, nonce) pair.** With ChaCha20-Poly1305 and AES-GCM, encrypting
> two different messages under the same key *and* nonce is catastrophic — it leaks the
> XOR of the plaintexts and can expose the authentication key. Generate a fresh nonce
> with `random_bytes(12)` for every message, or use a strictly increasing counter, and
> transmit it alongside the ciphertext (the nonce is not secret).

## Key exchange — X25519

`stdlib::crypto::x25519` is X25519 Diffie-Hellman (RFC 7748): two parties who have
never met each derive a shared secret over a public channel. It is the key-agreement
half of a modern handshake.

| Function | Signature | Description |
| --- | --- | --- |
| `x25519_generate` | `pub fn x25519_generate() -> !string` | A fresh 32-byte secret from the CSPRNG. |
| `x25519_base` | `pub fn x25519_base(scalar: string) -> string` | The 32-byte public key for a secret. |
| `x25519` | `pub fn x25519(scalar: string, point: string) -> !string` | The 32-byte shared secret from your secret + a peer's public key. |

```glide
import stdlib::crypto::x25519::*;
import stdlib::crypto::hkdf::*;

fn main() -> !i32 {
    // Alice and Bob each make a secret and publish the matching public key.
    let a_sec: string = x25519_generate()?;
    let a_pub: string = x25519_base(a_sec);
    let b_sec: string = x25519_generate()?;
    let b_pub: string = x25519_base(b_sec);

    // Each side combines its own secret with the peer's public key.
    let a_shared: string = x25519(a_sec, b_pub)?;
    let b_shared: string = x25519(b_sec, a_pub)?;
    println!(a_shared.eq(b_shared));     // true — identical shared secret

    // Never use the raw DH output as a key: run it through HKDF first.
    let session_key: string = hkdf("", a_shared, "session key v1", 32)?;
    println!(session_key.len());         // 32
    return ok(0);
}
```

`x25519` **rejects a small-order (all-zero) result** with an `err` — RFC 7748 requires
callers to reject a degenerate shared secret, and the primitive does it for you.

> [!note]
> For the NIST curves, `stdlib::crypto::p256` offers the equivalent ECDH:
> `p256_ecdh(secret, peer_pubkey)` returns the shared X-coordinate, with
> `p256_generate` / `p256_pubkey` for the keys. `stdlib::crypto::p384` provides
> `p384_ecdh` for the 384-bit curve. X25519 is the preferred default; use the P-curves
> when a peer or certificate requires them.

> [!mistake]
> The raw output of any Diffie-Hellman is **not** a key — it is a curve point with
> structure, not uniform bytes. Always run it through HKDF (or at least a hash) with a
> context label before using it to encrypt, exactly as the example above does.

## Signatures — P-256 ECDSA

`stdlib::crypto::p256` provides ECDSA over NIST P-256 (secp256r1): a private key signs
a message digest, and anyone holding the public key can verify it — the basis of
certificate signatures and signed tokens.

| Function | Signature | Description |
| --- | --- | --- |
| `p256_generate` | `pub fn p256_generate() -> !string` | A fresh 32-byte private scalar. |
| `p256_pubkey` | `pub fn p256_pubkey(secret: string) -> !string` | The 65-byte uncompressed public key (`0x04‖X‖Y`). |
| `ecdsa_sign` | `pub fn ecdsa_sign(secret: string, hash32: string) -> !string` | Sign a **32-byte** digest; returns a 64-byte `r‖s`. |
| `ecdsa_verify` | `pub fn ecdsa_verify(pubkey: string, hash32: string, signature: string) -> !i32` | `ok(1)` valid, `ok(0)` invalid. |

You sign a **hash**, not the message: hash with `sha256` first, then sign the 32-byte
digest.

```glide
import stdlib::crypto::*;
import stdlib::crypto::p256::*;

fn main() -> !i32 {
    let secret: string = p256_generate()?;
    let pubkey: string = p256_pubkey(secret)?;   // 65 bytes

    let digest: string = sha256("transfer $100");
    let sig: string = ecdsa_sign(secret, digest)?;   // 64 bytes (r‖s)

    println!(ecdsa_verify(pubkey, digest, sig)?);            // 1  — valid
    // A different message hashes differently, so the old signature fails.
    println!(ecdsa_verify(pubkey, sha256("transfer $900"), sig)?);  // 0
    return ok(0);
}
```

> [!note]
> `ecdsa_verify` returns `!i32` (`1`/`0`), not `!bool` — check `== 1`. Each signature
> draws a fresh random nonce internally and retries on a degenerate value, so signing
> the same message twice yields two different (equally valid) signatures.

> [!tip]
> For the other algorithms in the same family: `stdlib::crypto::p384` verifies P-384
> ECDSA (`ecdsa_p384_verify`), and `stdlib::crypto::rsa` handles RSA with both
> PKCS#1 v1.5 and PSS (`rsa_pkcs1_verify`, `rsa_pss_verify`, and the matching signers).
> These exist mainly so the TLS and X.509 layers can validate certificates signed with
> whatever algorithm a CA chose.

## Certificates — X.509, ASN.1 & PEM

The certificate layer is what makes TLS possible, and it is pure Glide too. It is
built in three tiers:

- **`stdlib::crypto::asn1`** — a DER reader and writer. DER is the binary TLV encoding
  every certificate uses; `der_read`/`der_expect`/`der_content` walk a structure and
  `der_seq`/`der_integer`/`der_oid_encode` build one.
- **`stdlib::crypto::pem`** — `pem_decode` / `pem_certificates` unwrap the
  `-----BEGIN …-----` Base64 armour into raw DER.
- **`stdlib::crypto::x509`** — `cert_parse` turns DER into a `*Cert`, and
  `cert_verify_signature`, `cert_matches_hostname` (RFC 6125), `cert_is_time_valid`,
  and `verify_chain` (against `load_system_roots`, the OS trust store) do validation.

For testing and local servers, `stdlib::crypto::x509_gen` can **mint a self-signed
P-256 certificate** end to end:

```glide
pub struct SelfSigned {
    pub cert_der: string,   // the DER-encoded certificate
    pub key: string,        // 32-byte P-256 private scalar
    pub pubkey: string,     // 65-byte uncompressed public key
}

pub fn generate_self_signed(
    cn: string, dns_names: *Vector<string>, days: i32, now_epoch: i64
) -> !*SelfSigned
```

```glide
import stdlib::crypto::x509_gen::*;
import stdlib::crypto::x509::*;

fn main() -> !i32 {
    let names: *Vector<string> = Vector::new();
    names.push("localhost");
    names.push("example.test");

    // A self-signed leaf for `localhost`, valid 365 days from an epoch time.
    let ss: *SelfSigned = generate_self_signed("localhost", names, 365, 1700000000)?;
    println!(ss.key.len());        // 32  — the P-256 private key
    println!(ss.pubkey.len());     // 65  — the uncompressed public key

    // Parse the DER back and validate it.
    let cert: *Cert = cert_parse(ss.cert_der)?;
    println!(cert_matches_hostname(cert, "example.test"));   // true (SAN match)
    println!(cert_is_time_valid(cert, 1700000001));          // true
    // Self-signed: the cert's own public key verifies its signature.
    println!(cert_verify_signature(cert, ss.pubkey)?);       // true
    return ok(0);
}
```

The private key and DER come straight out of the primitives you've already met:
`p256_generate` for the key, `sha256` + `ecdsa_sign` for the signature, and the
`asn1` writer for the encoding. A generated cert plugs directly into the TLS server in
[TLS & secure networking](/book/33-tls-and-secure-networking).

> [!warn]
> A self-signed certificate is for **development and testing only** — a client that
> trusts it is trusting a key with no third-party attestation. Production servers need
> a certificate signed by a CA the peer's trust store already contains. Use
> `verify_chain` / `load_system_roots` to validate real certificates against the OS
> trust store; never disable verification in production.

## Why "don't roll your own" still holds

Every primitive here is small and its API is right in front of you — which is exactly
the trap. Composing them wrong is how real systems leak keys: reusing a nonce, using a
raw DH output as a key, comparing MACs with `==`, signing a message instead of its
hash, trusting a self-signed cert in production. The primitives are constant-time and
vector-checked so *they* are correct; the burden that remains is composing them
correctly. When a higher-level protocol already exists — TLS for a secure channel,
HKDF for key derivation, an AEAD for message encryption — use it rather than
assembling one from parts.

> [!recap]
> `stdlib::crypto` is a pure-Glide, no-OpenSSL suite of constant-time primitives, each
> gated in CI on its RFC / NIST CAVP / Wycheproof vectors. Everything is bytes-in,
> bytes-out over `string`. Hash and authenticate with `sha256`/`sha512`/`hmac_*`;
> stretch a secret into keys with HKDF-SHA-256; draw real entropy from
> `random_bytes` / `random_u64` (the *only* RNG for keys and nonces); encrypt with an
> AEAD (`aead_encrypt` / `aes_gcm_encrypt`, returning `ciphertext‖tag`, never reusing a
> nonce); agree on a secret with `x25519` (then HKDF it); sign and verify with P-256
> `ecdsa_sign` / `ecdsa_verify` over a `sha256` digest; and parse or mint certificates
> with the `asn1` / `pem` / `x509` / `x509_gen` tier. The primitives are correct — your
> job is to compose them correctly, or better, to let TLS do it for you.

## See also

- [Encoding](/book/27-encoding) — `hex_encode` / `b64_encode` for turning raw digests
  and keys into printable text, and the `sha256`/`sha1`/`hmac_sha256` overview.
- [TLS & secure networking](/book/33-tls-and-secure-networking) — the pure-Glide TLS
  1.2/1.3 stack that these primitives, HKDF, and X.509 are built into.
- [Random](/book/26-random) — the fast, seedable, *non-cryptographic* generators;
  contrast with `csprng` above.
