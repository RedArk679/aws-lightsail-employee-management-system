# Google Workspace OAuth sign-in

## Recorded integration

The staging architecture shows Google Workspace as the external identity provider and an application callback endpoint. The snapshot also notes that Google sign-in was pending confirmation that the exact callback URI had been saved in the OAuth client configuration.

This document describes the intended integration flow; it does not claim that the current live sign-in has been verified.

## Authentication flow

```mermaid
sequenceDiagram
    actor Employee
    participant App as Employee application
    participant Google as Google Workspace
    Employee->>App: Select Google sign-in
    App->>Google: Redirect to OAuth authorisation
    Google->>Employee: Authenticate and request consent as configured
    Employee->>Google: Complete sign-in
    Google-->>App: Redirect to registered callback URI
    App->>Google: Exchange authorisation code as implemented
    Google-->>App: Return token response
    App->>App: Validate identity and establish application session
    App-->>Employee: Authenticated application session
```

## Callback configuration

The redirect URI configured in the Google OAuth client must exactly match the callback URI used by the application, including:

- Scheme (HTTPS).
- Hostname.
- Path.
- Any relevant trailing slash or URI encoding.

Use a placeholder in public documentation, for example:

`https://<application-host>/<oauth-callback-path>`

Do not publish OAuth client secrets, access tokens, refresh tokens, private keys, or service-account JSON files.

## Verification checklist

- [ ] Confirm the OAuth consent screen and authorised domains.
- [ ] Confirm the correct OAuth client is used for the staging environment.
- [ ] Confirm the registered redirect URI exactly matches the application callback.
- [ ] Confirm HTTPS is used for the callback.
- [ ] Test successful sign-in with an authorised test account.
- [ ] Test denial, cancellation, expired state, and invalid callback scenarios.
- [ ] Validate OAuth state and token handling in the application.
- [ ] Confirm the application maps the Google identity to the correct local user and role.
- [ ] Confirm logout invalidates the application session.

## Identity and authorisation

Successful Google authentication should not automatically grant access to every employee record or administrative function. The application must separately enforce its own role and record-level authorisation rules.
