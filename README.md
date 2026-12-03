# AWS Lightsail Employee Management System

A sanitised technical case study documenting the staging deployment of an employee management application on **AWS Lightsail**.

This portfolio project describes the architecture, deployment model, authentication integration, operational considerations, and security controls for a PHP application hosted on a Debian Linux server.

> **Disclosure and confidentiality:** This repository is an independently prepared, sanitised portfolio case study. It is not the application source repository and does not contain Asian Hope employee records, credentials, private keys, service-account files, production configuration, or confidential screenshots. Hostnames, IP addresses, callback URLs, usernames, database identifiers, and other environment-specific values are intentionally replaced with placeholders. Publish only with the organisation's approval.

## Project at a glance

| Area | Documented design |
|---|---|
| Cloud hosting | AWS Lightsail virtual server |
| Region | Asia Pacific (Singapore), `ap-southeast-1` |
| Operating system | Debian 12 |
| Web server | Apache HTTP Server |
| Application runtime | PHP 8.5 (as recorded in the staging architecture; verify against the deployed host before treating as a final inventory) |
| Dependency management | Composer |
| Database | MariaDB on the same Lightsail server |
| TLS | Certbot-managed certificate and renewal |
| Identity integration | Google Workspace OAuth 2.0 web sign-in |
| Public web access | TCP 80 and 443 |
| Administration | SSH/SFTP restricted to an approved trusted IPv4 address (/32) |

## Architecture

The diagram below is a logical representation of the supplied staging architecture. It deliberately omits the actual public IP, domain, server name, OAuth callback URL, database name, and account identifiers.

![Sanitised AWS Lightsail architecture](architecture/lightsail-architecture.png)

The editable Mermaid version is maintained in [architecture/architecture.md](architecture/architecture.md).

## Repository map

- [Architecture](architecture/architecture.md) — system components, traffic paths, trust boundaries, and Mermaid diagrams.
- [Deployment overview](deployment/deployment-overview.md) — host setup and application deployment sequence.
- [Web and TLS](deployment/web-and-tls.md) — Apache virtual host, HTTPS, and certificate renewal.
- [Application and data](application/application-and-data.md) — PHP application, uploads, and local MariaDB.
- [Google Workspace OAuth](authentication/google-workspace-oauth.md) — sign-in flow and callback configuration.
- [Security controls](security/security-controls.md) — network exposure, SSH, secrets, permissions, and hardening priorities.
- [Operations](operations/operations.md) — backups, patching, monitoring, recovery, and maintenance checklist.
- [Lessons learned](lessons-learned/lessons-learned.md) — design trade-offs and future improvements.

## Current staging checkpoint

The supplied architecture snapshot records HTTPS and database setup as complete. It also records Google sign-in as pending final confirmation of the exact callback URI in the OAuth client configuration. Treat this as a historical checkpoint from the diagram, not a statement about the system's current live status.

## Important design characteristics

1. **Single-server deployment:** Apache, the PHP application, and MariaDB are shown on one Lightsail instance. This keeps the initial deployment straightforward, but it creates a shared failure and resource boundary.
2. **Restricted administration:** SSH/SFTP access is intended to be limited to a trusted source address. Public web traffic is separate from administrative access.
3. **TLS at the web server:** Apache terminates HTTPS using a Certbot-managed certificate.
4. **External identity provider:** Google Workspace handles the user authentication flow; the application receives the OAuth callback.
5. **Private configuration:** Environment files and service-account material are stored outside the public web root and must never be committed to source control.

## Scope and accuracy

This repository documents the architecture visible in the supplied diagram and identifies areas that require operational verification. It does not claim independent verification of the AWS account, live firewall rules, application code, OAuth configuration, backups, monitoring, or production readiness.

Before publishing, confirm that the organisation authorises public disclosure of this sanitised case study. Do not add real infrastructure identifiers or sensitive operational details.

## Future improvements to document

- Confirm the deployed PHP version and supported dependency versions.
- Verify Google OAuth redirect URI and sign-in end-to-end.
- Establish and test automated database and file backups.
- Add monitoring, log retention, and alerting.
- Review application upload validation and storage isolation.
- Evaluate separating the database from the web host as availability and scale requirements grow.
- Document a repeatable recovery and rollback procedure.

---
*Prepared as a professional cloud engineering portfolio example by RedArk Cyber Labs.*
