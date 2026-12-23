[← SSH Samples](../README.md)

# MikroTik RouterOS (SSH Batch Mode)

Manages local MikroTik RouterOS v7 accounts over non-interactive SSH batch mode (`ExecuteCommand`) using RouterOS CLI commands. Supports password verification and rotation, account discovery, account enable/disable, JIT group elevation/demotion (`read` / `write` / `full` / custom groups), and RouterOS v7.10+ SSH key management.

**Platform Script:** [`MikroTikRouterOS.json`](./MikroTikRouterOS.json)

## Target System

MikroTik RouterOS v7 (v7.10+ required for `/user/ssh-keys/add key="..."`).

## Operations Implemented

| Operation | Description |
| --- | --- |
| `DiscoverSshHostKey` | Discovers the RouterOS SSH host key for asset trust. |
| `CheckSystem` | Connects over SSH and runs `/system/identity/print without-paging`. |
| `CheckPassword` | Verifies the managed account's stored password via direct non-interactive SSH login (`RequestTerminal: false`). |
| `ChangePassword` | Verifies the user exists and updates the password via `/user/set [find where name="..."] password="..."` (safely escaping `\`, `"`, `$`, `?`, with `CommandContainsSecret: true`). |
| `DiscoverAccounts` | Enumerates all RouterOS local users via `:foreach i in=[/user/find] do={:put [/user/get $i name]}` and emits them via `WriteDiscoveredAccount`. |
| `EnableAccount` | Enables the user via `/user/enable [find where name="..."]`. |
| `DisableAccount` | Disables the user via `/user/disable [find where name="..."]`. |
| `ElevateAccount` | Sets the user's RouterOS group to the requested group in `PrivilegeGroupMembership` (e.g. `["full"]` or `["write"]`) via `/user/set [find where name="..."] group="..."`. |
| `DemoteAccount` | Reverts the user's RouterOS group to `DemotedGroup` (default `read`) via `/user/set [find where name="..."] group="..."`. |
| `CheckSshKey` | Checks whether the user has a matching SSH key registered under `/user/ssh-keys` (matched by `key-owner` comment). |
| `ChangeSshKey` | Adds `NewSshKey` via `/user/ssh-keys/add user="..." key="..."` and removes `OldSshKey` by `key-owner` comment. |
| `DiscoverAuthorizedKeys` | Queries `/user/ssh-keys` for the account (`key-type` and `key-owner`). |

## Prerequisites

- SSH service enabled on RouterOS (`/ip/service/enable ssh`) and reachable from SPP (if restricting `chain=input`, allow TCP port 22 from SPP's IP).
- A RouterOS service account (`FuncUserName`) in the **`full`** group (or a custom group with `ssh`, `read`, `write`, `policy`, and `password` permissions).

## Deployment

1. Validate the script against your SPP appliance:
   `Test-SafeguardCustomPlatformScript -ScriptFile ./MikroTikRouterOS.json`
2. Create a custom platform named **MikroTik RouterOS** and upload the script:
   `Import-SafeguardCustomPlatformScript -PlatformToEdit "MikroTik RouterOS" -ScriptFile ./MikroTikRouterOS.json`
3. Create an asset pointing to your MikroTik's IP (e.g. `10.0.8.1`), discover its SSH host key, and configure the service account (`FuncUserName` + password or SSH key).
4. Test with `Test-SafeguardAsset -ExtendedLogging`.
5. For JIT elevation, set **JIT Privilege Group Membership** (`PrivilegeGroupMembershipList`) on managed accounts to the target RouterOS group (e.g. `["full"]`) and optionally customize `DemotedGroup` (default `read`).

## Parameters

| Parameter | Operations | Default | Description |
| --- | --- | --- | --- |
| `Port` | All | `22` | SSH port on the RouterOS device. |
| `Timeout` | All | `20` | SSH connection timeout in seconds. |
| `CheckHostKey` | All SSH ops | `true` | Enforce SSH host key verification. |
| `PrivilegeGroupMembership` | `ElevateAccount`, `DemoteAccount` | — | Target RouterOS group name(s) (e.g. `["full"]`). |
| `DemotedGroup` | `DemoteAccount` | `read` | RouterOS group to revert the user to when demoted. |

## Limitations / RouterOS Notes

- **SSH key enrolled disables SSH password login:** On MikroTik RouterOS, once a user has any key imported under `/user/ssh-keys`, RouterOS automatically disables SSH password authentication for that user (requiring `publickey` only). Consequently, `CheckPassword` (which authenticates via SSH password login) will report a mismatch for key-enrolled users; use `CheckSshKey` for SSH-key-authenticated accounts and `CheckPassword` for password-only accounts.

## Related

- [SSH platform patterns](../../../docs/guides/ssh-platforms.md)
- [JIT elevation guide](../../../docs/guides/jit-elevation.md)
- [Testing and debugging](../../../docs/guides/testing-and-debugging.md)
