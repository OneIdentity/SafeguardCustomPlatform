[← HTTP Samples](../README.md)

# OneLogin REST API (Full Lifecycle)

Manages OneLogin user accounts over the OneLogin REST API (`v1`/`v2`) using OAuth 2.0 client credentials. Supports password verification and rotation, paginated account discovery, account enable/disable, and Just-In-Time (JIT) role elevation/demotion with bounded verification polling.

**Platform Script:** [`OneLogin.json`](./OneLogin.json)

## Target System

OneLogin cloud tenants (`<subdomain>.onelogin.com`).

## Operations Implemented

| Operation | Description |
| --- | --- |
| `CheckSystem` | Authenticates with OAuth 2.0 client credentials (`POST /auth/oauth2/v2/token`), verifies user-read access (`GET /api/2/users?limit=1`), and revokes the access token. |
| `CheckPassword` | Validates the managed account's stored password via `POST /api/1/login/auth` (automatically derives the OneLogin subdomain from `Address` unless `Subdomain` is specified). |
| `ChangePassword` | Looks up the user by username (falling back to email) and rotates the password via `PUT /api/2/users/{id}`. |
| `DiscoverAccounts` | Enumerates OneLogin users with paginated `GET /api/2/users?limit=<PageLimit>&page=<N>` calls and emits them via `WriteDiscoveredAccount`. |
| `EnableAccount` | Looks up the user and sets OneLogin `status` to `1` (Active) via `PUT /api/2/users/{id}`. |
| `DisableAccount` | Looks up the user and sets OneLogin `status` to `2` (Suspended) via `PUT /api/2/users/{id}`. |
| `ElevateAccount` | Verifies the user is active, resolves each role in `PrivilegeGroupMembership` via `GET /api/2/roles?name=...`, assigns the user (`POST /api/2/roles/{roleId}/users`), and polls until membership is confirmed (bounded by `MaxRetries`). |
| `DemoteAccount` | Resolves each role in `PrivilegeGroupMembership`, removes the user (`DELETE /api/2/roles/{roleId}/users`), and polls until removal is confirmed (bounded by `MaxRetries`). |

## Prerequisites

- Outbound HTTPS access from SPP to `https://<subdomain>.onelogin.com` (or configured via HTTP proxy parameters).
- A OneLogin OAuth 2.0 API credential pair with **Manage All** scope (required for setting passwords and managing role assignments):
  - Configure the **Client ID** as the SPP service account username (`FuncUsername`).
  - Configure the **Client Secret** as the SPP service account password (`FuncPassword`).
- An SPP Password Rule / Profile that satisfies your OneLogin tenant's user password policy (for example, minimum length and character complexity). If OneLogin rejects a generated password, `ChangePassword` logs the HTTP 422 validation message from OneLogin.

## Deployment

1. Validate the script against your SPP appliance:
   `Test-SafeguardCustomPlatformScript -ScriptFile ./OneLogin.json`
2. Create a custom platform in SPP and upload the script:
   `Import-SafeguardCustomPlatformScript -PlatformToEdit "OneLogin" -ScriptFile ./OneLogin.json`
3. Create an asset using the custom platform with `NetworkAddress` set to `<subdomain>.onelogin.com`.
4. Configure the service account using your OneLogin API Client ID and Client Secret, and assign a compatible Password Profile.
5. Run `Test-SafeguardAsset -ExtendedLogging` to verify connectivity, then add or discover managed accounts.
6. For JIT role elevation, populate **JIT Privilege Group Membership** (`PrivilegeGroupMembershipList`) on managed accounts with the exact OneLogin role names.

## Parameters

| Parameter | Operations | Default | Description |
| --- | --- | --- | --- |
| `Subdomain` | `CheckPassword` | First DNS label of `Address` | Optional OneLogin subdomain override sent to `/api/1/login/auth`. |
| `ValidatePolicy` | `ChangePassword` | `true` | When `false`, appends `?validate_policy=false` to `PUT /api/2/users/{id}`. |
| `PageLimit` | `DiscoverAccounts` | `50` | Number of users per page (OneLogin v2 maximum is `50`). |
| `ActiveOnly` | `DiscoverAccounts` | `false` | When `true`, only emits users with `status == 1` (Active). |
| `RetryIntervalSeconds` | `ElevateAccount`, `DemoteAccount` | `5` | Seconds between role-membership verification polls. |
| `MaxRetries` | `ElevateAccount`, `DemoteAccount` | `12` | Maximum verification poll attempts before failing instead of hanging indefinitely. |
| `SkipServerCertValidation` | All | `false` | Controls TLS certificate validation. |
| `HttpProxyUri`, `HttpProxyPort`, `HttpProxyUserName`, `HttpProxyPassword` | All | — | Optional outbound HTTP proxy settings. |

## Differences from `onelogin-jit`

- Implements full password management (`CheckPassword` and `ChangePassword`) and `DiscoverAccounts` in addition to `EnableAccount`, `DisableAccount`, `ElevateAccount`, and `DemoteAccount`.
- Caps role-membership verification polling with `MaxRetries` so failed downstream provisioning does not leave tasks pending indefinitely.
- Uses `UrlEncode` for usernames and role names in query strings, and revokes the OAuth access token in `Finally` blocks safely even when authentication fails early.

## Related

- [OneLogin JIT add-on sample](../onelogin-jit/README.md)
- [HTTP platform patterns](../../../docs/guides/http-platforms.md)
- [JIT elevation guide](../../../docs/guides/jit-elevation.md)
- [Reserved parameters reference](../../../docs/reference/reserved-parameters.md)
- [Testing and debugging](../../../docs/guides/testing-and-debugging.md)
