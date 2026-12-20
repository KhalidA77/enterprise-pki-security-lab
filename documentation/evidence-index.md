# Evidence index

All images are cropped excerpts from original lab terminal screenshots. Cropping removes routine setup output, typos, login banners and unrelated information; the result lines are not reconstructed or edited. Fingerprints are public identifiers, not private keys. The intentionally unsuccessful HTTPS trust test is retained because it demonstrates validation behavior.

| File | Purpose |
|---|---|
| [01](../screenshots/01-https-root-ca.png) | HTTPS root certificate metadata |
| [02](../screenshots/02-website-certificate.png) | Signed web certificate verification |
| [03](../screenshots/03-ssh-certificate-details.png) | SSH user certificate scope and lifetime |
| [04](../screenshots/04-ssh-client-authentication.png) | Client-side accepted certificate and session |
| [05](../screenshots/05-ssh-server-audit.png) | Server-side audit evidence |
| [06](../screenshots/06-untrusted-ca.png) | Expected TLS trust failure |
| [07](../screenshots/07-trusted-https.png) | Verified TLS 1.3 success |
| [08](../screenshots/08-tls12-and-redirect.png) | TLS 1.2 and HTTPS redirection |
| [09](../screenshots/09-legacy-tls-attempts.png) | Legacy attempts blocked by client settings |
