<!-- desc: Secure networking in pure Glide — TLS 1.2/1.3 client and server with no OpenSSL, HTTPS through the HTTP client, fail-closed X.509 chain verification against the OS trust store, RFC 6125 hostname matching, PEM decoding, self-signed P-256 certificate generation, STARTTLS upgrades for mail, an insecure test mode, and a note on the pure-Glide QUIC groundwork. -->
<!-- keywords: TLS, TLS 1.2, TLS 1.3, SSL, HTTPS, X.509, certificate, chain verification, trust store, CA bundle, root certificate, RFC 6125, hostname verification, SNI, ALPN, PEM, DER, ECDSA, P-256, secp256r1, RSA, X25519, AEAD, AES-GCM, ChaCha20-Poly1305, self-signed, STARTTLS, insecure, TlsConfig, TlsStream, TlsListener, https_listen, verify_chain, load_system_roots, cert_parse, generate_self_signed, QUIC, no OpenSSL, pure Glide -->
# TLS and secure networking

> [!learn]
> How Glide speaks TLS with no OpenSSL underneath: connecting a verified TLS client, making HTTPS requests, checking a certificate chain against the operating system's trust store, matching a hostname the way RFC 6125 says to, decoding PEM, minting a self-signed certificate, running a TLS server, and promoting a plaintext connection to TLS with STARTTLS. Where the insecure escape hatch is and why you must never ship it.

The [previous chapter](/book/32-net) built the transport floor: IP addressing, DNS, TCP, UDP, the socket foundation. This one is about doing all of that *securely* — wrapping a byte stream in TLS so nobody on the wire can read or tamper with it, and proving the server on the other end is who it claims to be.

The headline is that **there is no OpenSSL**. `stdlib::net::tls` is written in Glide, top to bottom: the record layer, the handshake state machine, and X.509 verification all ride the pure-Glide cryptography in [`stdlib::crypto`](/book/28-cryptography). Every build stays fully static — no `libssl`, no `libcrypto`, no `-lssl -lcrypto` link line, nothing to install on the target. The old `GLIDE_TLS_BACKEND=openssl` switch is **gone**: there is only one backend now, and it is Glide.

That has three consequences worth stating up front:

- A binary that talks HTTPS runs on a bare box with no TLS libraries present.
- Cross-compiling a networked program never drags in a platform OpenSSL.
- The trust decisions — which roots you trust, how a hostname is matched, when a chain is rejected — are Glide code you can read, in this chapter's modules.

## What the stack covers

The implementation is deliberately scoped to the modern, safe subset of TLS. Knowing the edges keeps you from reaching for something that was left out on purpose.

**Supported:**

- **Client and server**, both TLS 1.3 and TLS 1.2. The client tries 1.3 first and falls back to 1.2 for 1.2-only servers; the server version-dispatches on the ClientHello.
- **Certificate keys**: ECDSA (P-256 / P-384) and RSA (PKCS#1 v1.5 + PSS) for verification; ECDSA P-256 and RSA for the server side.
- **Key exchange**: X25519 and secp256r1, ECDHE only (forward secrecy always).
- **AEAD ciphers**: AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305.
- **X.509**: DER parsing, chain building and verification against the OS trust store, RFC 6125 hostname matching, self-signed P-256 generation.

**Deliberately left out** (legacy or unsafe): TLS 1.0/1.1 and SSLv3, CBC cipher suites, RC4, 3DES, static-RSA and finite-field DH key exchange, DSA, and renegotiation.

**Not yet implemented**: client certificates (mTLS), session resumption / tickets / 0-RTT, OCSP/CRL revocation checking, and HTTP/3. The `attach()` STARTTLS path speaks TLS 1.3 only (see [STARTTLS](#starttls-promoting-a-plaintext-connection) below) — every modern mail host is fine, a hypothetical 1.2-only STARTTLS server is not.

## Import

```glide
// TLS transport
import stdlib::net::tls::*;          // TlsConfig, TlsStream, TlsListener

// The crypto pieces TLS verification is built from (also usable directly)
import stdlib::crypto::pem::*;       // pem_decode, pem_certificates, PemBlock
import stdlib::crypto::x509::*;      // Cert, cert_parse, verify_chain, load_system_roots
import stdlib::crypto::x509_gen::*;  // generate_self_signed, SelfSigned

// HTTPS rides the ordinary HTTP client
import stdlib::http::client::*;      // http_get, HttpClient
import stdlib::http::{HttpResponse}; // the response type it returns
import stdlib::http::*;              // https_listen (server side)
```

## Module map

| module | what it gives you |
| --- | --- |
| `stdlib::net::tls` | The TLS transport: `TlsConfig` (client options), `TlsStream` (a connected TLS socket, also a `Stream`), `TlsListener` (server accept loop), and `tls_attach_server` (inline STARTTLS upgrade). Pure Glide, no OpenSSL. |
| `stdlib::crypto::pem` | PEM ↔ DER: `pem_decode` splits a `-----BEGIN … -----` document into `PemBlock`s; `pem_certificates` pulls out just the certificate bodies. |
| `stdlib::crypto::x509` | Certificate parsing and trust: `cert_parse`, `cert_matches_hostname`, `cert_is_time_valid`, `cert_verify_signature`, `verify_chain` (fail-closed), and `load_system_roots` (the OS trust store). |
| `stdlib::crypto::x509_gen` | `generate_self_signed` — mint a self-signed P-256 leaf certificate for local dev and testing. |
| `stdlib::http::client` | The HTTP client, which speaks `https://` over this TLS stack transparently. |
| `stdlib::http` | `https_listen` — an HTTPS server that terminates TLS and routes like `http_listen`. |
| `stdlib::net::quic` | Pure-Glide QUIC transport **groundwork** (RFC 9000 / 9001). Not a stable API and not wired to HTTP/3 yet — see the [note at the end](#quic-groundwork-not-yet-http3). |

## The TLS client — `TlsConfig` and `TlsStream`

A client connection is two types: a `TlsConfig` describing *how* to connect, and a `TlsStream` — the connected, encrypted socket you read and write.

### `TlsConfig`

```glide
pub struct TlsConfig {
    pub verify: bool,     // validate the peer cert + hostname (always true in prod)
    pub min_proto: i32,   // 0=TLS1.0 1=TLS1.1 2=TLS1.2 3=TLS1.3 minimum (default 2)
    pub alpn: string,     // comma-separated ALPN list, e.g. "h2,http/1.1"; "" disables
}
```

- `TlsConfig::client() -> *TlsConfig` — the default: `verify = true`, minimum TLS 1.2, no ALPN.
- `TlsConfig::client_insecure() -> *TlsConfig` — verification **off**. Local dev only — see [the warning below](#the-insecure-escape-hatch).
- `cfg.free()` — release the config.

`alpn` and `min_proto` are plain fields, so tune them after construction:

```glide
let cfg: *TlsConfig = TlsConfig::client();
defer cfg.free();
cfg.alpn = "h2,http/1.1";   // advertise HTTP/2, then HTTP/1.1
cfg.min_proto = 3;          // require TLS 1.3, refuse anything older
```

### `TlsStream`

`TlsStream::connect(host, port, cfg)` resolves the host through DNS, opens a TCP connection, and runs the handshake. The hostname you pass drives both SNI (which certificate the server presents) and certificate verification (which name the certificate must be valid for) — you never pass the two separately, so they can't drift apart.

```glide title="tls-client.glide (requires network — shown for shape)"
import stdlib::net::tls::*;
import stdlib::io::*;

fn main() -> i32 {
    let cfg: *TlsConfig = TlsConfig::client();
    cfg.alpn = "h2,http/1.1";
    let r: !*TlsStream = TlsStream::connect("example.com", 443, cfg);
    cfg.free();
    if !r.is_ok() {
        eprintln(r.unwrap_err());
        return 1;
    }
    let s: *TlsStream = r.unwrap();
    defer s.close();

    println!("version:", s.version());   // => version: 3
    println!("cipher:", s.cipher());      // => cipher: TLS_AES_128_GCM_SHA256
    println!("alpn:", s.alpn());          // => alpn: h2

    let w: !i32 = s.write_all("GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n");
    if !w.is_ok() { return 1; }
    let body: !string = s.read_to_end();
    if body.is_ok() { println!(body.unwrap().len(), "bytes"); }
    return 0;
}
```

The connection method surface:

- `TlsStream::connect(host: string, port: i32, cfg: *TlsConfig) -> !*TlsStream` — DNS + TCP + handshake in one call.
- `TlsStream::attach(tcp: *TcpStream, hostname: string, cfg: *TlsConfig) -> !*TlsStream` — upgrade an existing plaintext `TcpStream` (STARTTLS; see [below](#starttls-promoting-a-plaintext-connection)).

I/O — the string forms truncate at a NUL byte, the `Stream` forms are binary-safe:

- `stream.write(data: string) -> !i32` — write once, may be partial.
- `stream.write_all(data: string) -> !i32` — loop until every byte is sent.
- `stream.read(max: i32) -> !string` — read up to `max` bytes; `ok("")` is a clean peer close (EOF).
- `stream.read_to_end() -> !string` — read until EOF (for `Connection: close` responses).
- `stream.read_bytes(buf: *u8, max: i32) -> !i32` / `stream.write_bytes(buf: *u8, n: i32) -> !i32` — the binary-safe `Stream` trait methods.

Connection info and teardown:

- `stream.version() -> i32` — `3` for TLS 1.3, `2` for TLS 1.2.
- `stream.cipher() -> string` — the negotiated suite, e.g. `TLS_AES_128_GCM_SHA256`.
- `stream.alpn() -> string` — the negotiated ALPN protocol, or `""`.
- `stream.close()` — shut down TLS, close the socket, free the stream.

Because `TlsStream` implements the same `Stream` trait as `TcpStream`, higher layers (WebSocket, the HTTP client, HTTP/2) hold a `*dyn Stream` and never branch on "is this TLS?" — the encryption is invisible above the transport.

> [!note] `set_timeout_ms` is a no-op here
> The plaintext `TcpStream` has a real `set_timeout_ms`, but on a `TlsStream` the method exists only for interface parity — the pure-Glide backend manages its own socket deadlines. Don't rely on it to bound a slow TLS read.

## HTTPS through the HTTP client

You rarely hand-roll HTTP over a `TlsStream`. The [HTTP client](/book/32-net) speaks `https://` transparently: the same `http_get` / `HttpClient` you use for `http://` opens a verified TLS connection when the scheme is `https`, negotiates ALPN, and even upgrades to HTTP/2 if the server agrees.

```glide title="https-get.glide (requires network — shown for shape)"
import stdlib::http::client::*;
import stdlib::http::{HttpResponse};

fn main() -> i32 {
    let r: !*HttpResponse = http_get("https://example.com/");
    if !r.is_ok() { println!(r.unwrap_err()); return 1; }
    let resp: *HttpResponse = r.unwrap();
    println!("status:", resp.status);     // => status: 200
    println!("bytes:", resp.body.len());
    return 0;
}
```

There is no OpenSSL behind that call and nothing special to configure — verification against the OS trust store is on by default. The package manager rides the same stack: `glide add` and `glide fetch` download over this in-process TLS with no `curl` and no system TLS library.

## Verification: fail-closed, against the OS trust store

When `verify` is true (the default and the only sane production setting), a handshake is accepted only if the server's certificate chain **verifies to a trusted root** and the certificate is **valid for the hostname you connected to**. Any failure — a broken chain, an expired certificate, a name mismatch, an untrusted issuer — aborts the connection with an error. The policy is **fail-closed**: verification returns success only when every check passes, never on doubt.

The trust anchors come from the operating system. `load_system_roots` reads the platform CA bundle:

```glide title="trust-store.glide"
import stdlib::crypto::x509::*;

fn main() -> i32 {
    let roots: !*Vector<*Cert> = load_system_roots();
    if !roots.is_ok() { println!(roots.unwrap_err()); return 1; }
    println!("trusted roots:", roots.unwrap().len());   // => trusted roots: 121
    return 0;
}
```

It searches the usual bundle locations (`/etc/ssl/certs/ca-certificates.crt` on Debian/Ubuntu/Alpine, `/etc/pki/tls/certs/ca-bundle.crt` on Fedora/RHEL, `/etc/ssl/cert.pem` on macOS/BSD) and parses each certificate, skipping any that fail so one malformed entry never poisons the store. Set `GLIDE_CA_BUNDLE` to point at a specific bundle and override the search entirely — handy for pinning to a corporate root or a test CA.

> [!note] The count is system-dependent
> `121` above is one machine's bundle. The number depends on the OS and how recently its `ca-certificates` package was updated — expect anywhere from tens to a few hundred.

### The verification primitives

`verify_chain` is what the handshake calls internally, and you can call it yourself to audit a certificate outside a live connection:

```glide
pub fn verify_chain(leaf: *Cert, intermediates: *Vector<*Cert>,
                    roots: *Vector<*Cert>, hostname: string, now: i64) -> !bool
```

It walks from `leaf` up through the supplied `intermediates` to a trusted `root`, checking at each step that the certificate is inside its validity window at `now` (epoch seconds), that non-leaf certificates carry the CA flag, that each signature verifies against its issuer's public key, and that `leaf` is authorized for `hostname`. It returns `ok(true)` only on complete success, or an `err` naming the **first** failure ("hostname does not match certificate", "certificate is expired or not yet valid", "unable to build chain to a trusted root", …). The finer-grained checks are exposed too:

- `cert_parse(der: string) -> !*Cert` — parse one DER certificate.
- `cert_matches_hostname(cert: *Cert, hostname: string) -> bool` — RFC 6125 name matching (below).
- `cert_is_time_valid(cert: *Cert, now_epoch: i64) -> bool` — validity-window check.
- `cert_verify_signature(cert: *Cert, issuer_pubkey: string) -> !bool` — one signature, given the issuer's public key.

### RFC 6125 hostname matching

`cert_matches_hostname` implements the modern rule: **if the certificate has any subjectAltName dNSName, the Common Name is ignored** and the name must match a SAN; the CN is only a legacy fallback for certificates with no SAN. A leftmost `*` wildcard matches exactly one label — `*.example.com` matches `api.example.com` but not `example.com` and not `a.b.example.com`. This is the check that stops a certificate for `good.com` from being accepted for `evil.com`, and it's the reason you pass the hostname to `connect` rather than trusting whatever name the server volunteers.

## Decoding PEM

Certificates and keys travel as PEM — base64-wrapped DER between `-----BEGIN … -----` / `-----END … -----` markers. `stdlib::crypto::pem` turns that text back into DER bytes.

```glide title="pem-decode.glide"
import stdlib::crypto::pem::*;

fn main() {
    let text: string = "-----BEGIN CERTIFICATE-----\nMIIB\n-----END CERTIFICATE-----\n";
    let blocks: *Vector<*PemBlock> = pem_decode(text);
    println!("blocks:", blocks.len());                 // => blocks: 1
    for let i: i32 = 0; i < blocks.len(); i++ {
        let b: *PemBlock = blocks.get(i);
        println!(b.label, "->", b.der.len(), "DER bytes");  // => CERTIFICATE -> 3 DER bytes
    }
    let certs: *Vector<string> = pem_certificates(text);
    println!("certificates:", certs.len());            // => certificates: 1
}
```

- `pem_decode(text: string) -> *Vector<*PemBlock>` — every block, in order. Each `PemBlock` carries its `label` (`"CERTIFICATE"`, `"EC PRIVATE KEY"`, …) and the decoded `der` bytes. Malformed or non-base64 blocks are skipped rather than aborting the parse — CA bundles sometimes carry comments between certs.
- `pem_certificates(text: string) -> *Vector<string>` — just the DER bodies of the `CERTIFICATE` blocks, ready to hand to `cert_parse`.

## Generating a self-signed certificate

For local development and tests you need a certificate without a CA. `generate_self_signed` mints a P-256 leaf for a Common Name and a set of DNS SANs, valid for a number of days from a start time:

```glide
pub fn generate_self_signed(cn: string, dns_names: *Vector<string>,
                            days: i32, now_epoch: i64) -> !*SelfSigned
```

The result bundles the DER certificate with its private key:

```glide
pub struct SelfSigned {
    pub cert_der: string,   // the DER-encoded certificate
    pub key: string,        // 32-byte P-256 private scalar
    pub pubkey: string,     // 65-byte uncompressed public key
}
```

Mint one, then round-trip it back through the parser and confirm the hostname logic — a good sanity check that the SAN was written correctly:

```glide title="self-signed.glide"
import stdlib::crypto::x509_gen::*;
import stdlib::crypto::x509::*;
import stdlib::time::*;

fn main() -> i32 {
    let names: *Vector<string> = Vector::new();
    names.push("localhost");
    names.push("dev.local");
    let now: i64 = Time::now_utc().unix();

    let r: !*SelfSigned = generate_self_signed("localhost", names, 365, now);
    if !r.is_ok() { println!(r.unwrap_err()); return 1; }
    let ss: *SelfSigned = r.unwrap();
    println!("cert DER bytes:", ss.cert_der.len());      // => cert DER bytes: 336
    println!("private scalar bytes:", ss.key.len());     // => private scalar bytes: 32
    println!("public key bytes:", ss.pubkey.len());      // => public key bytes: 65

    // Round-trip: parse the DER we just produced and check the hostname.
    let cr: !*Cert = cert_parse(ss.cert_der);
    if !cr.is_ok() { println!(cr.unwrap_err()); return 1; }
    let cert: *Cert = cr.unwrap();
    println!("subject CN:", cert.subject_cn);            // => subject CN: localhost
    println!("SAN entries:", cert.san_dns.len());        // => SAN entries: 2
    println!("matches localhost:", cert_matches_hostname(cert, "localhost")); // => true
    println!("matches evil.com:", cert_matches_hostname(cert, "evil.com"));   // => false
    return 0;
}
```

`cert_der` is DER; the certificate DER length varies a little with the random serial number, but the key (32 bytes) and public key (65 bytes) are fixed P-256 sizes.

To serve the certificate you need it on disk as PEM, which is just the DER base64-wrapped in the right markers (there is no built-in PEM encoder yet, but it is a few lines over `b64_encode`):

```glide title="pem-wrap.glide"
import stdlib::base64::*;

fn pem_wrap(label: string, der: string) -> string {
    let b64: string = b64_encode(der);
    let mut out: string = "-----BEGIN ".concat(label).concat("-----\n");
    let mut i: i32 = 0;
    while i < b64.len() {
        let end: i32 = if i + 64 < b64.len() { i + 64 } else { b64.len() };
        out = out.concat(b64.substring(i, end)).concat("\n");
        i = i + 64;
    }
    return out.concat("-----END ").concat(label).concat("-----\n");
}

fn main() {
    print!(pem_wrap("CERTIFICATE", "hello"));
    // => -----BEGIN CERTIFICATE-----
    //    aGVsbG8=
    //    -----END CERTIFICATE-----
}
```

## The TLS server — `TlsListener`

Server-side, a `TlsListener` holds the server identity (certificate chain + private key, loaded from PEM files) and the listening TCP socket. `accept` blocks for the next client, runs the handshake, and hands back a ready `TlsStream`.

```glide title="tls-server.glide (binds a port — shown for shape)"
import stdlib::net::tls::*;
import stdlib::io::*;

fn handle(s: *TlsStream) {
    defer s.close();
    s.write_all("HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nhi");
}

fn main() -> i32 {
    let r: !*TlsListener = TlsListener::bind(8443, "fullchain.pem", "privkey.pem");
    if !r.is_ok() { eprintln(r.unwrap_err()); return 1; }
    let l: *TlsListener = r.unwrap();
    defer l.close();
    println!("TLS server on :8443");
    while true {
        let a: !*TlsStream = l.accept();
        if !a.is_ok() { continue; }   // skip clients whose handshake fails
        spawn handle(a.unwrap());      // one coroutine per connection
    }
    return 0;
}
```

The listener surface:

- `TlsListener::bind(port, cert_path, key_path) -> !*TlsListener` — bind `0.0.0.0:port`, load the PEM cert chain and private key, start listening. Errors describe the failing step (bind, PEM parse, key/cert mismatch). Certificate keys may be ECDSA P-256 or RSA.
- `TlsListener::bind_alpn(port, cert_path, key_path, alpn_csv) -> !*TlsListener` — same, but advertise ALPN protocols (server-preference order, first client match wins). `https_listen` uses this to offer `h2,http/1.1`.
- `listener.accept() -> !*TlsStream` — block, handshake, return a stream.
- `listener.accept_raw() -> !i64` / `listener.attach(fd) -> !*TlsStream` — split accept: `accept_raw` returns the raw fd so a slow handshake can be finished on a worker thread via `attach`, keeping one silent client from stalling the accept loop.
- `listener.close()` — free the identity and the listening socket.

### An HTTPS server without the boilerplate

For an actual web server you don't drive `TlsListener` by hand — `https_listen` terminates TLS and routes exactly like `http_listen` from the [networking chapter](/book/32-net), so your handler never sees the encryption:

```glide title="https-server.glide (binds a port — shown for shape)"
import stdlib::http::*;

fn root(req: *HttpRequest) -> HttpResponse {
    return HttpResponse::ok().body("hello over TLS");
}

fn main() -> i32 {
    let r: !i32 = https_listen(8443, "cert.pem", "key.pem", root);
    if !r.is_ok() { println!(r.unwrap_err()); return 1; }
    return 0;
}
```

`https_listen(port, cert_path, key_path, handler)` binds with ALPN `h2,http/1.1`, so HTTP/2-capable browsers negotiate the binary protocol and everyone else falls back to HTTP/1.1 — all transparent to the handler. The `HttpRequest` carries a `tls: bool` that is `true` for connections that arrived this way.

## STARTTLS: promoting a plaintext connection

Some protocols — SMTP, IMAP, POP3, FTP — open in plaintext and negotiate the upgrade to TLS inline, only *after* a `STARTTLS`-style command. `TlsStream::attach` runs the handshake on top of a `TcpStream` you have already connected and spoken a little plaintext over:

```glide title="starttls.glide (requires network — shown for shape)"
import stdlib::net::tcp::*;
import stdlib::net::tls::*;
import stdlib::io::*;

fn main() -> i32 {
    let tr: !*TcpStream = TcpStream::connect_host("smtp.example.com", 587);
    if !tr.is_ok() { eprintln(tr.unwrap_err()); return 1; }
    let tcp: *TcpStream = tr.unwrap();
    tcp.write_all("EHLO client\r\nSTARTTLS\r\n");
    // ... read the "220 Ready to start TLS" reply on tcp ...

    let cfg: *TlsConfig = TlsConfig::client();
    let r: !*TlsStream = TlsStream::attach(tcp, "smtp.example.com", cfg);
    cfg.free();
    if !r.is_ok() { eprintln(r.unwrap_err()); return 1; }
    let s: *TlsStream = r.unwrap();
    defer s.close();
    s.write_all("EHLO client\r\n");   // the rest of the session is encrypted
    return 0;
}
```

On success the returned `TlsStream` **owns** the underlying fd — do **not** call `tcp.close()`, or the socket is double-closed; the `TcpStream` wrapper is freed for you. The hostname you pass to `attach` still drives verification, so a STARTTLS upgrade is exactly as safe as a direct connect. The [mail chapter](/book/34-mail) uses this to secure SMTP/IMAP/POP3 sessions.

`attach()` speaks TLS 1.3 only — it can't reconnect on an in-use socket to retry a lower version. Every current mail provider negotiates 1.3, so this is not a practical limitation, but a legacy 1.2-only STARTTLS server would fail here.

For the server side of the same dance, `tls_attach_server(conn_fd, cert_path, key_path) -> !*TlsStream` wraps an already-accepted plaintext connection in TLS after the client asks to upgrade.

## The insecure escape hatch

`TlsConfig::client_insecure()` (and the `verify` field it sets to `false`) turns off certificate and hostname validation. The handshake still runs and the traffic is still encrypted, but the server is no longer authenticated — anyone who can intercept the connection can impersonate it. It exists for one reason: talking to a self-signed dev server on your own machine.

```glide title="insecure.glide (localhost dev only — shown for shape)"
import stdlib::net::tls::*;
import stdlib::io::*;

fn main() -> i32 {
    let cfg: *TlsConfig = TlsConfig::client_insecure();   // DO NOT ship this
    let r: !*TlsStream = TlsStream::connect("localhost", 8443, cfg);
    cfg.free();
    if !r.is_ok() { eprintln(r.unwrap_err()); return 1; }
    let s: *TlsStream = r.unwrap();
    defer s.close();
    s.write_all("GET / HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n");
    return 0;
}
```

> [!warn] Never ship `client_insecure`
> Disabling verification defeats the entire point of TLS — an encrypted channel to an unauthenticated peer is a channel to an attacker who got in the middle. Use it only against `localhost` with a certificate you generated yourself, and never let it reach production. If you need to trust a *specific* non-public root, set `GLIDE_CA_BUNDLE` to a bundle that includes it and keep `verify = true`.

## QUIC groundwork (not yet HTTP/3)

`stdlib::net::quic` contains a pure-Glide implementation of the QUIC transport crypto (RFC 9000 / 9001): Initial key derivation, AEAD packet protection, and header protection, reusing the same TLS 1.3 key schedule and AEADs as the rest of the stack. It is **groundwork, not a stable API** — there is no QUIC connection object you should build on, and it is not wired to an HTTP/3 client or server. HTTP/3 was removed in 0.9.0 (the old implementation pulled in ngtcp2, nghttp3, and OpenSSL's QUIC) and will return later on top of this pure-Glide transport. For now, treat `net::quic` as an internal building block, not something to import in application code.

## Where to next

- [Networking, HTTP & URL](/book/32-net) — the transport layer TLS wraps: TCP, DNS, the HTTP client and server, WebSocket.
- [Cryptography](/book/28-cryptography) — the primitives underneath: ECDSA and RSA signatures, X25519, the AEADs, hashing, and the CSPRNG the certificate generator draws from.
- [Mail](/book/34-mail) — SMTP/IMAP/POP3, which lean on the STARTTLS upgrade from this chapter.

> [!recap]
> Glide's TLS is pure Glide — no OpenSSL, no link-time C, fully static — and `GLIDE_TLS_BACKEND=openssl` is gone. A verified client is `TlsConfig::client()` plus `TlsStream::connect`; HTTPS "just works" through the HTTP client. Verification is fail-closed against the OS trust store (`load_system_roots`, overridable with `GLIDE_CA_BUNDLE`) with RFC 6125 hostname matching. `pem_decode` reads certificates, `generate_self_signed` mints a P-256 leaf for dev, `TlsListener` / `https_listen` serve TLS, and `TlsStream::attach` promotes a plaintext connection for STARTTLS. `client_insecure()` disables verification for localhost testing only — never ship it. QUIC exists as pure-Glide groundwork but is not yet an HTTP/3 API.
