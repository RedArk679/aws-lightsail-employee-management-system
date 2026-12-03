# Operations and maintenance

## Routine operating model

A small single-server deployment still needs a repeatable operational process. Assign an owner and record completion for each task.

| Frequency | Activity |
|---|---|
| Daily / automated | Check service availability, disk space, and critical error alerts |
| Weekly | Review security updates, web logs, authentication failures, and backup status |
| Monthly | Apply planned patches, review accounts and firewall rules, check dependency updates |
| Quarterly | Test database and file restoration, review access permissions, and exercise recovery steps |
| After every release | Validate application health, authentication, database connectivity, uploads, and downloads |

## Backup scope

The system's recoverability depends on more than a database dump. Define and test backups for:

- MariaDB application database.
- Employee documents and application-managed uploaded files.
- Required application configuration and deployment metadata.
- Any other persistent data required to restore service.

Secrets in backups must be encrypted and access-controlled. Keep backup copies separate from the server being protected, define retention periods, and test restoration into a controlled environment.

## Recovery flow

```mermaid
flowchart TD
    A["Service failure or data loss detected"] --> B["Declare incident and identify impact"]
    B --> C["Protect evidence and prevent further damage"]
    C --> D["Select known-good backup and application release"]
    D --> E["Restore host / application / database / files"]
    E --> F["Validate permissions, HTTPS and OAuth"]
    F --> G{"Application and data verified?"}
    G -->|"No"| H["Investigate and repeat recovery"]
    H --> E
    G -->|"Yes"| I["Return service and monitor"]
    I --> J["Document cause, actions and improvements"]
```

## Recovery objectives

The organisation should define recovery time objective (RTO) and recovery point objective (RPO) based on business requirements. Do not claim an RTO or RPO until it has been agreed and demonstrated through testing.

## Operational runbook checklist

- [ ] Confirm instance health and available disk space.
- [ ] Confirm Apache and MariaDB services are healthy.
- [ ] Review relevant application and web-server logs.
- [ ] Confirm TLS certificate validity and renewal mechanism.
- [ ] Confirm backups completed and are stored separately.
- [ ] Perform periodic restore tests.
- [ ] Review administrator access and SSH source restrictions.
- [ ] Review application accounts and roles.
- [ ] Record changes, incidents, and maintenance actions.
