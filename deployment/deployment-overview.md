# Deployment overview

## Environment recorded in the architecture

- Cloud service: AWS Lightsail
- Region: Asia Pacific (Singapore), `ap-southeast-1`
- Operating system: Debian 12
- Web server: Apache
- Application: PHP with Composer-managed dependencies
- Database: MariaDB on the same host
- TLS: Certbot-managed certificate

The architecture snapshot labels this as a staging environment. Confirm the current environment and installed package versions before using this document as an operational runbook.

## High-level deployment sequence

```mermaid
flowchart TD
    A["Prepare AWS Lightsail instance"] --> B["Apply OS updates and baseline hardening"]
    B --> C["Configure firewall and restricted administration"]
    C --> D["Install and configure Apache, PHP and required extensions"]
    D --> E["Deploy application release and Composer dependencies"]
    E --> F["Configure private runtime settings"]
    F --> G["Create database and least-privilege DB account"]
    G --> H["Configure DNS and Apache virtual host"]
    H --> I["Issue TLS certificate and verify HTTPS"]
    I --> J["Register and test Google OAuth callback"]
    J --> K["Run functional, security and recovery checks"]
```

## Deployment principles

1. Use a documented, repeatable release process.
2. Keep credentials and environment-specific configuration out of Git.
3. Restrict administrative access to approved source addresses.
4. Expose only the network ports required by the service.
5. Validate HTTPS, application health, database connectivity, and OAuth independently.
6. Record changes and retain a known-good rollback point.

## Values intentionally not included

Do not add real public IP addresses, production hostnames, SSH keys, passwords, API tokens, OAuth client secrets, service-account JSON, database credentials, or private employee data to this repository.

## Verification checklist

- [ ] Confirm instance region, OS release, and current patch level.
- [ ] Confirm installed PHP version and required extensions.
- [ ] Confirm Apache virtual host and document root.
- [ ] Confirm only required inbound ports are open.
- [ ] Confirm SSH source restriction in both cloud and host firewall layers.
- [ ] Confirm application runtime configuration is outside the public web root.
- [ ] Confirm database is not listening on a public interface.
- [ ] Confirm HTTPS and certificate renewal.
- [ ] Confirm OAuth redirect URI and end-to-end sign-in.
- [ ] Confirm backup and restore procedures.
