# Application and data layer

## Recorded application design

The architecture identifies:

- A PHP employee management application.
- Composer-managed PHP dependencies.
- Authorised employee-document downloads.
- Upload directories writable by the web application.
- MariaDB running locally on the Lightsail host.
- A dedicated application database account with privileges limited to the application database.

The database name, account name, file paths, and actual employee data are intentionally omitted.

## Application request and data flow

```mermaid
flowchart TD
    Browser["Authorised employee browser"] -->|"HTTPS request"| Apache["Apache"]
    Apache --> PHP["PHP application"]
    PHP -->|"Query / update"| DB[("Local MariaDB")]
    PHP -->|"Authorised document request"| Files["Protected document storage"]
    PHP -->|"Validated upload"| Uploads["Application upload directory"]
    Config["Private runtime configuration"] -.-> PHP
```

## Database security

- Use a dedicated application database account rather than a database administrator account.
- Grant only the permissions the application needs on its own database.
- Keep the database bound to localhost when no remote database access is required.
- Do not expose the MariaDB port to the public internet.
- Back up the database regularly and test restoration.
- Keep database credentials in private runtime configuration.

## File upload and download security

The diagram indicates application-writable upload directories and authorised employee-document downloads. These are sensitive areas and should receive particular attention.

- Validate file type using server-side checks; do not trust the browser-supplied content type.
- Apply file size limits and safe filename handling.
- Prevent uploaded files from being executed as PHP or other server-side code.
- Store sensitive documents outside the public web root where practical.
- Require server-side authorisation for every document download.
- Log access events without logging document contents or sensitive tokens.
- Define retention and deletion rules for employee documents.

## Data protection

Employee records and documents are sensitive organisational data. Do not place real records, database dumps, screenshots, or anonymisation-reversible examples in this public repository.
