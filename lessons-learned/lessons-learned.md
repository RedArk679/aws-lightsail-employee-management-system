# Lessons learned and architecture considerations

This page records engineering considerations arising from the architecture. Add measured observations only after validating them in the environment.

## What the design makes straightforward

- A single Lightsail server provides a relatively simple starting point for hosting a web application.
- Apache, PHP, and MariaDB on one host reduce the number of infrastructure components to operate.
- Certbot automates certificate lifecycle tasks.
- Google Workspace OAuth delegates the primary sign-in flow to an established identity provider.
- Restricting SSH access to a trusted source address reduces unnecessary administrative exposure.

## Trade-offs and risks to manage

### Single-host dependency
The application, web server, and database share one host. A host-level outage or compromise can affect the complete application stack. Resource contention can also affect both application and database performance.

### Database locality
A local database avoids a separate network dependency, but it is not independently scalable or highly available. Backups and restoration testing are essential.

### Sensitive document handling
Employee documents require strong access control, safe upload handling, secure storage, and clear retention rules.

### Staging versus production
A staging environment should use test data and credentials distinct from production. Do not assume that a successful staging deployment proves production readiness.

## Potential future evolution

```mermaid
flowchart TD
    Current["Current documented pattern\nSingle Lightsail host"] --> A["Improve baseline\nPatching, backups, monitoring, hardening"]
    A --> B["Improve release process\nRepeatable deployment and rollback"]
    B --> C["Review data tier\nManaged database if justified"]
    C --> D["Review availability\nRecovery strategy and redundancy"]
    D --> E["Review scale and security\nCentralised logs, secrets, and access"]
```

These are options for future assessment, not claims that the current design is deficient or that a migration is already planned. Select improvements based on availability requirements, data sensitivity, operational capability, and total cost.

## Portfolio reflection prompts

When adding further project detail, answer these using verified facts:

1. What deployment or operational problem did this architecture solve?
2. Which decisions were made to balance cost, simplicity, and security?
3. How was the application validated after deployment?
4. What monitoring and backup evidence exists?
5. What would be changed if user load or availability requirements increased?
6. Which tasks were personally designed, implemented, reviewed, or maintained?

Do not invent metrics, user counts, performance results, savings, or security outcomes. Clearly distinguish personal contributions from team or vendor work.
