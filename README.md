# Enterprise PKI & Secure Communications Lab

**Linux security engineering • Internal PKI • HTTPS/TLS • Certificate-based SSH authentication**

A hands-on, two-VM Linux lab built from a clean Ubuntu installation to demonstrate how an organization can establish certificate trust, protect web communications, and authenticate remote administrators with short-lived SSH certificates.

This project originated as a university cybersecurity assignment and was implemented in an independently configured VMware environment with instructor approval. It is a controlled enterprise-style simulation, not a production deployment.

## Project outcomes

| Control | Verified result |
|---|---|
| Internal HTTPS PKI | Private root CA issued a valid server certificate |
| HTTPS certificate validation | Client rejected an unknown CA and succeeded when given the verified root |
| Transport encryption | TLS 1.2 and TLS 1.3 connections succeeded |
| HTTP handling | Plain HTTP returned a permanent redirect to HTTPS |
| SSH authentication | Independent client authenticated with an Ed25519 user certificate |
| Audit evidence | Server logs independently recorded certificate-based authentication |

## Architecture

![Two-VM PKI architecture showing separate HTTPS and SSH signing authorities and the client-server trust relationships](diagrams/architecture.png)

Both VMs were deployed on a VMware NAT network using static private addresses. The server hosted Apache, OpenSSH, and two independent signing authorities; the client tested HTTPS trust and SSH authentication from another system. The CAs share a VM for lab simplicity, not because this is an ideal production design.

| Component | Technology |
|---|---|
| Virtualization | VMware Workstation |
| Operating system | Ubuntu Server 24.04 LTS |
| X.509 PKI | OpenSSL |
| Web service | Apache HTTP Server |
| Remote administration | OpenSSH |
| Evidence collection | curl, certificate inspection, systemd journal |

## 1. Public key infrastructure

I separated HTTPS and SSH signing because the two protocols use distinct certificate formats and trust mechanisms. Both CA signing keys were passphrase-protected and access to their private files was restricted. The HTTPS root used RSA 4096 with SHA-256, CA-only extensions and a path length of zero. The SSH authority used Ed25519.

![HTTPS root CA certificate constraints and validity](screenshots/01-https-root-ca.png)

*Evidence: the root certificate is self-issued and restricted to certificate and CRL signing.*

The website used its own RSA 2048-bit key and a CA-signed, one-year X.509 certificate containing the lab DNS name and IP address as Subject Alternative Names.

![Website certificate verification and issuer](screenshots/02-website-certificate.png)

*Evidence: OpenSSL reports successful certificate-chain verification.*

## 2. HTTPS and TLS security

Apache was configured for HTTPS on port 443 with TLS 1.2 and TLS 1.3. The web server's private key was restricted to root, while the public certificate was available to the service. The HTTPS client validated the issuing CA and website identity; verification was never bypassed.

### Trust validation: negative and positive tests

The initial connection failed because the independently deployed client did not trust the private CA. This was expected and demonstrated that certificate validation was active.

![Unknown CA rejection](screenshots/06-untrusted-ca.png)

After the root certificate's fingerprint was verified and the public root was supplied to the client, the TLS connection succeeded. The output confirmed a matching hostname, TLS 1.3, AES-256-GCM encryption, certificate verification and HTTP 200.

![TLS 1.3 and successful certificate verification](screenshots/07-trusted-https.png)

I also verified TLS 1.2 and corrected the initial plain HTTP behavior by configuring permanent HTTPS redirection.

![Successful TLS 1.2 and permanent redirect](screenshots/08-tls12-and-redirect.png)

## 3. Certificate-based SSH authentication

The client retained its own passphrase-protected private key. The separate SSH CA issued a short-lived user certificate with a designated principal and approximately 24-hour validity. The SSH server relied on the CA public key for certificate trust. Private signing keys were never distributed to the client.

![SSH user certificate metadata and validity](screenshots/03-ssh-certificate-details.png)

A remote login from the client succeeded using the signed certificate. The local passphrase unlocked the private key; the server account password was not used during this test.

![SSH client accepts certificate authentication](screenshots/04-ssh-client-authentication.png)

Server-side authentication logs corroborated the client evidence by recording the accepted Ed25519 certificate, certificate identity, signing CA and opened session.

![Server-side log confirms certificate authentication](screenshots/05-ssh-server-audit.png)

## 4. Troubleshooting and validation

The project required diagnosing DHCP being disabled on the existing virtual network, Apache configuration warnings, a missing SSH runtime directory after reboot, and an expected private-CA trust failure. I validated service syntax and repeated the relevant tests after corrections rather than assuming configuration changes had succeeded.

See the [engineering notes](documentation/engineering-notes.md) and [validation matrix](documentation/validation-results.md) for details, rationale, evidence and limitations.

## 5. Security considerations

This lab demonstrates working controls, not a fully hardened production environment. Password authentication remained enabled on the SSH server; password fallback was excluded for the certificate test. Default certificate extensions were retained. Both CAs reside on the server, and certificate rotation, revocation enforcement, independent legacy-TLS server testing, and full patch compliance were not demonstrated.

In production I would isolate the CA keys, plan recovery and revocation, reduce authentication privileges, validate certificate expiry enforcement, review patch status, and centralize relevant logging.

## Skills demonstrated

- Linux administration and virtual networking
- X.509 certificate trust, key protection and certificate constraints
- TLS configuration and hostname validation
- Certificate-based SSH authentication and access scope
- Service configuration validation and systematic troubleshooting
- Audit-log interpretation and evidence-based security testing
- Technical documentation and production-risk awareness

## Documentation

- [Engineering notes and design decisions](documentation/engineering-notes.md)
- [Security validation matrix](documentation/validation-results.md)
- [Evidence index](documentation/evidence-index.md)
- [Technical references](documentation/references.md)

Screenshots are original lab captures, cropped to relevant evidence. This repository intentionally contains no passwords, private keys, certificate artifacts, or executable credential-management procedures.

**Author:** Khalid Abduljabbar  
**Completed:** December 2026
