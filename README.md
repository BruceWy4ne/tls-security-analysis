# tls-security-analysis

Deep analysis of a TLS 1.2 handshake, certificate validation, cipher suite negotiation, ECDHE key exchange, and TLS traffic decryption using Wireshark and SSLKEYLOGFILE.

---

## Overview

This project, completed for a graduate course at the University of Maryland, analyzes the TLS 1.2 connection establishment process between a Linux client (Firefox on an Ubuntu VM) and a remote HTTPS server. Using Wireshark packet captures, the TLS handshake was examined step by step to understand protocol negotiation, certificate validation, key exchange, and encrypted application layer communication.

The project also demonstrates HTTPS traffic decryption using exported TLS session secrets, allowing inspection of HTTP/2 and DNS over HTTPS traffic that would normally remain encrypted.

---

## Skills Demonstrated

* Network Security
* TLS 1.2 Analysis
* HTTPS Traffic Inspection
* Wireshark Packet Analysis
* Public Key Infrastructure (PKI)
* X.509 Certificate Validation
* ECDHE Key Exchange
* Forward Secrecy
* HTTP/HTTPS Protocol Analysis
* DNS-over-HTTPS (DoH)

---

## Tools Used

* Wireshark
* Firefox
* Ubuntu Linux
* TLS 1.2
* SSLKEYLOGFILE
* OpenSSL
* badssl.com

---

## Repository Structure

```text
tls-security-analysis/
│
├── README.md
├── captures/
│   └── tls_capture.pcapng
│
└── screenshots/
    ├── 01-ClientHello.png
    ├── 02-ServerHello.png
    ├── 03-Certificate.png
    ├── 04-ClientKeyExchange.png
    ├── 05-TLSDecryption.png
    ├── 06-HTTPRequest.png
    ├── 07-HTTPResponse.png
    └── 08-openssl-s_client.png
```

---

## About the Capture Files

* Screenshots 01 to 04 come from a capture of a TLS 1.2 session to the badssl.com TLS 1.2 test server, where `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` was negotiated.
* `captures/tls_capture.pcapng` is a separate, later browsing capture. Most of its connections use TLS 1.3 (`TLS_AES_128_GCM_SHA256`), and its TLS 1.2 connections use `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`.
* The session key log file is not included, so the committed capture cannot be decrypted by others.

---

## TLS Handshake Workflow

```text
Client
  │
  ├── Client Hello
  │
Server
  ├── Server Hello
  ├── Certificate
  ├── Server Key Exchange
  │
Client
  ├── Client Key Exchange
  ├── Change Cipher Spec
  ├── Finished
  │
Server
  ├── Change Cipher Spec
  ├── Finished
  │
Encrypted Application Data
```

---

## Client Hello Analysis

![Client Hello](screenshots/01-ClientHello.png)

The TLS session begins with a Client Hello message, where the client advertises supported protocol versions, cipher suites, and TLS extensions.

### Key Observations

* TLS 1.2 requested by the client
* Client-generated random value included
* Multiple cipher suites offered
* Session negotiation initiated

---

## Server Hello Analysis

![Server Hello](screenshots/02-ServerHello.png)

The server responds by selecting the protocol version and cipher suite used for the session.

### Negotiated Cipher Suite

```text
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
```

This suite provides:

* ECDHE for ephemeral key exchange
* RSA for server authentication
* AES-256-GCM for encryption
* SHA-384 as the hash for key derivation (the TLS 1.2 PRF) and the Finished messages. Record integrity comes from AES-GCM itself, which is an authenticated encryption (AEAD) mode.

---

## Certificate Validation

![Certificate](screenshots/03-Certificate.png)

The server presents its X.509 certificate chain to prove ownership of the domain.

### Certificate Details

| Field            | Value         |
| ---------------- | ------------- |
| Subject          | *.badssl.com  |
| Issuer           | Let's Encrypt |
| Certificate Type | X.509         |

### Security Significance

The certificate chain establishes trust between the client and server and prevents impersonation attacks.

---

## Client Key Exchange

![Client Key Exchange](screenshots/04-ClientKeyExchange.png)

The negotiated cipher suite uses Elliptic Curve Diffie-Hellman Ephemeral (ECDHE) for key exchange.

### Key Findings

* Ephemeral public keys exchanged
* Shared secret generated independently by both parties
* Session keys derived without transmitting secrets
* Forward secrecy enabled

### Why Forward Secrecy Matters

Even if a server's private key is compromised in the future, previously captured TLS sessions cannot be decrypted.

---

## TLS Traffic Decryption

![TLS Decryption](screenshots/05-TLSDecryption.png)

TLS session secrets were exported using:

```bash
export SSLKEYLOGFILE=~/tls_keys.log
```

Wireshark was configured to use the exported secrets, allowing encrypted TLS traffic to be decrypted and analyzed.

### Decrypted Data Observed

* HTTP Requests
* HTTP Responses
* HTTP/2 Headers
* DNS-over-HTTPS Traffic

---

## HTTP Request Analysis

![HTTP Request](screenshots/06-HTTPRequest.png)

Note: this request is Firefox's captive portal check, which is sent over plain HTTP on port 80, so it was readable without decryption. It is included to show the fields of an HTTP request. The decrypted HTTPS traffic (HTTP/2 headers and DNS over HTTPS) is shown in the TLS Traffic Decryption screenshot above.

### Observed Fields

* Request Method
* Request URI
* Host Header
* User-Agent

Example:

```http
GET /canonical.html HTTP/1.1
Host: detectportal.firefox.com
```

---

## HTTP Response Analysis

![HTTP Response](screenshots/07-HTTPResponse.png)

The corresponding server response was successfully decrypted and inspected.

### Observed Fields

* HTTP Status Code
* Content-Type
* Content-Length
* Response Body

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

---

## Confirming the Handshake with OpenSSL

![OpenSSL s_client](screenshots/08-openssl-s_client.png)

`openssl s_client -connect tls-v1-2.badssl.com:1012 -tls1_2` confirms the same results from the command line:

* The certificate chain verifies from `*.badssl.com` through Let's Encrypt up to the ISRG Root X1 root CA (`Verification: OK`)
* `Server Temp Key: ECDH, prime256v1` shows an ephemeral key, which gives forward secrecy
* The negotiated protocol and cipher suite are TLS 1.2 with `ECDHE-RSA-AES256-GCM-SHA384`

The session master key printed by OpenSSL is redacted in the screenshot.

---

## Technical Findings

### TLS Version

The client and server successfully negotiated TLS 1.2.

### Cipher Suite Selection

The server selected:

```text
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
```

providing authenticated encryption and forward secrecy.

### Certificate Trust

The certificate chain was successfully validated through a trusted public Certificate Authority.

### Key Exchange

ECDHE was used to establish shared session keys while preventing long-term key compromise from exposing historical traffic.

### HTTPS Visibility

Using exported session secrets, encrypted TLS traffic was decrypted and inspected at the application layer.

---

## Security Concepts Demonstrated

### Public Key Infrastructure (PKI)

TLS relies on trusted Certificate Authorities to verify server identities and establish trust.

### Forward Secrecy

ECDHE generates unique session keys for every connection, preventing retrospective decryption of captured traffic.

### Authenticated Encryption

AES-GCM provides both confidentiality and integrity protection for application data.

### Secure Transport

TLS protects web traffic against:

* Eavesdropping
* Tampering
* Man-in-the-Middle Attacks
* Session Hijacking

---

## TLS 1.2 vs TLS 1.3 (observed in the capture)

* TLS 1.3 only allows forward secret key exchange and a short list of strong cipher suites.
* The TLS 1.3 handshake needs one round trip instead of two, and encrypts the server certificate.
* In TLS 1.3 the cipher suite name no longer includes the key exchange, for example `TLS_AES_128_GCM_SHA256`.

---

## Key Takeaways

* TLS negotiation begins with Client Hello and Server Hello messages.
* Certificates provide server authentication through trusted Certificate Authorities.
* ECDHE enables secure key exchange with forward secrecy.
* AES-GCM protects application data in transit.
* TLS traffic can be decrypted for analysis when session secrets are available.
* Wireshark provides visibility into both encrypted and decrypted protocol operations.

---

## References

* RFC 5246 – TLS 1.2
* Wireshark Documentation
* badssl.com
