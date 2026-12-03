# Web server and TLS

## Recorded design

The staging architecture shows Apache serving the application through a named virtual host, with the application document root set to an application directory. Certbot manages the TLS certificate and automatic renewal.

The public web entry points shown are:

- TCP 80: HTTP, used to redirect browser traffic to HTTPS.
- TCP 443: HTTPS application traffic.

## Request flow

```mermaid
flowchart TD
    Browser["Employee browser"] -->|"HTTP :80"| Apache["Apache virtual host"]
    Apache -->|"Redirect"| HTTPS["HTTPS :443"]
    Browser -->|"TLS connection"| HTTPS
    HTTPS --> Cert["TLS certificate"]
    HTTPS --> PHP["PHP application"]
    Cert --> Renew["Certbot renewal process"]
```

## Operational checks

- Confirm the Apache virtual host matches the intended hostname.
- Confirm the document root does not expose private configuration or deployment files.
- Confirm HTTP redirects to HTTPS.
- Confirm the certificate subject and expiry date.
- Confirm the renewal timer or scheduled renewal mechanism is active.
- Perform a renewal dry run during maintenance testing and record the result.
- Review Apache access and error logs for unexpected requests and application errors.

The supplied architecture snapshot records a successful renewal dry run. Re-run and record this check during ongoing operations; the screenshot is not proof of current certificate status.

## Hardening considerations

- Disable directory listing unless explicitly required.
- Keep Apache and PHP packages patched.
- Avoid exposing administrative tools through the public virtual host.
- Use secure response headers appropriate to the application.
- Ensure logs do not record passwords, session tokens, or sensitive employee information.
