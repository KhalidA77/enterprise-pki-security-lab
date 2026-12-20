# Security validation matrix

| Test | Expected | Observed | Assessment | Evidence |
|---|---|---|---|---|
| Root CA metadata | CA constraints and signing usage | CA:TRUE, pathlen:0, certificate/CRL signing | Pass | [01](../screenshots/01-https-root-ca.png) |
| Web certificate verification | Chain validates against root | server.crt: OK | Pass | [02](../screenshots/02-website-certificate.png) |
| SSH certificate metadata | User certificate with intended principal and short validity | Ed25519 certificate, designated principal, approx. 24h | Pass | [03](../screenshots/03-ssh-certificate-details.png) |
| Remote certificate authentication | Server accepts certificate | ED25519-CERT accepted; interactive session established | Pass | [04](../screenshots/04-ssh-client-authentication.png) |
| Server audit log | Corroborate authentication | Accepted publickey with ED25519-CERT, identity and CA | Pass | [05](../screenshots/05-ssh-server-audit.png) |
| HTTPS without trusted private root | Reject unknown issuer | SSL certificate problem, unknown CA | Expected rejection | [06](../screenshots/06-untrusted-ca.png) |
| HTTPS with verified root | Validate chain and hostname | TLS 1.3, AES-256-GCM, verification OK, HTTP 200 | Pass | [07](../screenshots/07-trusted-https.png) |
| TLS 1.2 | Successful connection | HTTP 200 with forced TLS 1.2 | Pass | [08](../screenshots/08-tls12-and-redirect.png) |
| HTTP redirect | 301 to HTTPS | 301 and HTTPS Location header | Pass | [08](../screenshots/08-tls12-and-redirect.png) |
| Legacy TLS 1.0/1.1 | No connection | Client OpenSSL reported no protocols available | Limited evidence: not independent proof of server rejection | [09](../screenshots/09-legacy-tls-attempts.png) |

## Interpretation

The strongest finding is the combination of independent client output and server logs for SSH, and the before/after trust tests for HTTPS. Successful authentication does not prove the SSH server accepts certificates exclusively; password authentication remained configured. The TLS results confirm modern protocol use and the intended policy, but the legacy attempts were stopped by client-side restrictions. No production compliance claims are made.
