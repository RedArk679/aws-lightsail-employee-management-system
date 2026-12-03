# Security controls and review

This page separates controls visible in the supplied architecture from recommended verification activities. It is not a penetration-test report or a certification of the deployment.

## Controls represented in the architecture

| Area | Design shown | Verification required |
|---|---|---|
| Cloud firewall | Public web access on TCP 80/443; SSH TCP 22 restricted to a trusted IPv4 /32 | Check actual Lightsail networking rules |
| Operating system | Debian 12 | Confirm patch status and supported lifecycle |
| Web transport | HTTPS with Certbot-managed certificate | Verify certificate, redirect, renewal and TLS configuration |
| Database | MariaDB local to Lightsail | Verify bind address and firewall; confirm no public exposure |
| Database account | Application-specific account with database-limited privileges | Review actual grants |
| Secrets | Private configuration outside public web root | Check permissions, backups, deployment process and access |
| Uploads | Web application writable directories | Verify execution prevention, validation and storage protection |
| Authentication | Google Workspace OAuth | Verify callback, state handling, identity mapping and session controls |

## Trust-boundary review

```mermaid
flowchart TD
    Internet["Untrusted internet"] -->|"80 / 443 only"| Edge["Cloud firewall"]
    Admin["Approved administrator IP"] -->|"22 · SSH/SFTP"| Edge
    Edge --> Host["Debian host"]
    Host --> Web["Apache / HTTPS"]
    Web --> App["PHP application"]
    App --> DB[("MariaDB · localhost")]
    App --> Secret["Private configuration"]
    App <-->|"OAuth flow"| IdP["Google Workspace"]
```

## Priority security review

### Network and administration
- Confirm the Lightsail firewall allows only required inbound ports.
- Restrict SSH to approved administrator source addresses.
- Use key-based SSH authentication and protect private keys.
- Review host firewall rules as well as cloud firewall rules.
- Disable unused services and remove unnecessary accounts.

### Host and web server
- Apply security updates on a defined schedule.
- Use least-privilege service accounts and file permissions.
- Ensure private files are outside the web root.
- Review Apache modules, virtual hosts, logs, and security headers.
- Avoid exposing staging services or debug output to the public.

### Application and data
- Enforce server-side authentication and authorisation for every sensitive action.
- Protect against common web application risks, including injection, broken access control, cross-site scripting, and insecure file upload.
- Keep dependencies updated and review Composer dependency advisories.
- Use prepared database statements and least-privilege database grants.
- Encrypt and restrict access to backups containing employee information.

### Secrets and OAuth
- Never commit environment files, service-account JSON, keys, or tokens.
- Restrict secret-file ownership and permissions to the required service identity.
- Rotate credentials if exposure is suspected.
- Validate OAuth state and use secure session cookie settings.
- Keep authentication separate from application authorisation.

## Evidence to retain privately

For internal operational assurance, retain dated evidence of firewall settings, patch status, database grants, certificate renewal, backup restoration tests, OAuth sign-in tests, and access-control tests. Do not upload sensitive screenshots or raw configuration to this public repository.
