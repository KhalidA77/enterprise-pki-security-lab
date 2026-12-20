# Engineering notes

## Scope and design

The objective was to establish confidentiality and authenticated access for a fictional internal organization. The environment was independently installed and consisted of a Linux server and a separate test client on a private VMware NAT network. A second VM was chosen to prove that the implementation worked across machines rather than only locally.

## Security decisions

| Decision | Rationale | Trade-off |
|---|---|---|
| Two signing authorities | TLS uses X.509 while OpenSSH uses a native certificate format; separate keys reduce cross-protocol exposure | Both signing keys still share one lab host |
| HTTPS root: RSA 4096, SHA-256, path length zero, 3,650 days | Strong root key with certificate-signing constraints; direct issuance was appropriate for the assignment | Long-lived root requires careful lifecycle management |
| HTTPS leaf: RSA 2048, 365 days, DNS/IP SANs, server-auth usage | Distinguishes server identity from the issuer; allows hostname and IP validation | An internal root requires controlled trust distribution |
| CA passphrase protection and restricted file permissions | Reduces casual access to signing keys | Does not replace isolation, backups or access auditing |
| Root-owned unencrypted Apache private key | Allows unattended service startup | Requires host security and strict access control |
| TLS 1.2 and 1.3 | Avoids older protocol versions while retaining compatibility | Client-only failures are insufficient proof of server-side rejection |
| Permanent HTTP redirect | Avoids serving the site content over plain HTTP | The first HTTP request is still unencrypted |
| Ed25519 SSH user CA and client key | Separate identity and signing authority with compact modern keys | CA trust must be managed carefully |
| Named principal and short validity | Limits intended account scope and certificate lifetime | Revocation and expiry denial were not tested independently |

## Troubleshooting case studies

### Network provisioning
DHCP was unavailable on the existing VMware NAT network. Static addresses were configured on the established subnet without changing the SOC lab network. The client successfully reached the server and external DNS/network destinations. This isolated connectivity issues from certificate problems.

### Apache configuration
The initial configuration produced a global server-name warning. After correcting the global server identity, Apache syntax validation succeeded. A later HTTP test showed that plaintext content was still served, so the HTTP virtual host was changed to redirect to HTTPS. Syntax validation and repeated client testing confirmed the corrected behavior.

### SSH runtime state after reboot
SSH was socket-activated. After reboot, the syntax checker reported a missing privilege-separation directory even though the SSH socket was listening. Repairing the temporary runtime directory resolved the syntax-check failure. The existing CA keys and website certificates did not need to be regenerated.

### Certificate trust failure
The first HTTPS request from the separate client failed because the internal issuer was not trusted. Instead of bypassing validation, I verified the public root certificate fingerprint and used that root for the test. The next request confirmed both the issuing chain and hostname.

## Production considerations

- Move signing authorities off the application host; keep the root offline where appropriate, with controlled issuance and backup.
- Apply least privilege, restrict certificate extensions and review credential lifecycle and revocation.
- Remove password fallback only after testing approved recovery methods and confirming access policies.
- Independently test old TLS protocol rejection with a capable test client.
- Confirm patch compliance, operational logging, monitoring, and time synchronization.
- Never distribute CA private keys or publish credentials.

These are improvements, not features claimed to have been implemented.
