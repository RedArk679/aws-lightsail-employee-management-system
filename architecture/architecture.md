# Architecture

## Sanitised logical architecture

The diagram reflects the staging design supplied for this case study. All environment-specific identifiers are intentionally replaced with placeholders.

```mermaid
flowchart LR
    Maintainer["Maintainer workstation"] -->|"SFTP / SSH · TCP 22 · trusted IP only"| Server
    User["Employee browser"] -->|"HTTPS · TCP 443"| DNS["Public DNS zone"]
    DNS -->|"A record → server public IP"| Server
    subgraph AWS["AWS account · ap-southeast-1"]
      subgraph Server["Lightsail virtual server · Debian 12"]
        Apache["Apache + Certbot\nHTTPS virtual host"]
        App["PHP employee management app\nComposer dependencies"]
        Config["Private configuration\nOutside public web root"]
        DB[("MariaDB\nLocal to the server")]
        Apache -->|"Passes application request"| App
        App -->|"SQL over localhost"| DB
        Config -.->|"Runtime secrets/configuration"| App
      end
    end
    Google["Google Workspace OAuth 2.0"] <-->|"Sign-in and authorised callback"| App
    Apache -->|"HTTP → HTTPS redirect"| User
```

## Component responsibilities

| Component | Responsibility |
|---|---|
| DNS provider | Resolves the application hostname to the server's static public address |
| AWS Lightsail | Provides the virtual server and network firewall controls |
| Debian 12 | Operating system for the application host |
| Apache | Accepts web requests, serves the configured virtual host, and handles HTTPS |
| Certbot | Obtains and renews the TLS certificate |
| PHP application | Implements employee-management workflows |
| Composer | Installs and manages PHP application dependencies |
| MariaDB | Stores application data locally on the Lightsail host |
| Google Workspace | Provides the external OAuth sign-in identity service |
| Private configuration | Supplies runtime configuration and sensitive material without placing it in the public web directory |

## Main request paths

### Employee web request

1. The employee opens the application hostname in a browser.
2. Public DNS resolves the hostname to the Lightsail static IP.
3. The browser connects over HTTPS.
4. Apache selects the matching virtual host and passes the request to the PHP application.
5. The application reads or writes data in the local MariaDB service as required.

### Google sign-in

1. The application initiates an OAuth sign-in request.
2. The user authenticates with Google Workspace.
3. Google redirects the browser to the registered application callback URI.
4. The application validates and processes the OAuth response according to its implementation.

The exact callback URI must match the authorised redirect URI configured in the Google OAuth client. Never publish the real URI if it reveals internal environment details.

### Administration and deployment

The diagram shows a maintainer transferring a deployment archive using SFTP/SSH. Administrative access is intended to be restricted to a trusted IPv4 address using a /32 rule. This is a control to verify in the live Lightsail firewall and host firewall, not an independently audited claim.

## Trust boundaries

- Public internet to Lightsail firewall.
- Maintainer workstation to SSH/SFTP service.
- Browser to Apache over TLS.
- PHP application to local database.
- PHP application to Google Workspace OAuth endpoints.
- Application process to private configuration and uploaded files.

## Deployment topology trade-off

The web server, application, and database share one virtual machine. This reduces initial infrastructure complexity, but also means that a host outage, resource exhaustion, or compromise can affect all three components. A later architecture review should consider managed database hosting, separate application tiers, and tested recovery procedures where justified by availability, security, and cost requirements.
