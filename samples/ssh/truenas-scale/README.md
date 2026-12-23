[← SSH Samples](../README.md)

# TrueNAS SCALE (SSH Batch Mode via `midclt`)

Manages local TrueNAS SCALE accounts over SSH batch mode (`ExecuteCommand`, no PTY) using TrueNAS's native `midclt` middleware CLI. Updating credentials, SSH authorized keys, account lock state, and sudo/group privileges through `midclt` keeps both the TrueNAS SQLite configuration database and the underlying Linux system (`/etc/shadow`, `~/.ssh/authorized_keys`, sudoers) in sync across reboots — unlike standard Debian/Linux password management scripts whose direct edits are overwritten by TrueNAS middleware.

Works across all TrueNAS SCALE releases, including 25.04+ (where TrueNAS deprecated REST API v2.0 in favor of WebSocket JSON-RPC), and allows Safeguard for Privileged Sessions (SPS) to record interactive SSH sessions.

**Platform Script:** [`TrueNasScale.json`](./TrueNasScale.json)

## Target System

TrueNAS SCALE (24.x, 25.x+).

## Operations Implemented

| Operation | Description |
| --- | --- |
| `DiscoverSshHostKey` | Discovers the TrueNAS SSH host key for asset trust. |
| `CheckSystem` | Connects over SSH and verifies middleware health with `midclt ping` (`pong`). |
| `CheckPassword` | Reads the account's shadow entry via `getent shadow` and verifies the stored password locally using `CompareShadowHash` (supports SHA-512 and yescrypt; falls back to SSH login if needed). |
| `ChangePassword` | Looks up the user ID via `midclt call user.query` and updates the password via `midclt call user.update` with username and new password passed over stdin (`InputContainsSecret: true`). |
| `DiscoverAccounts` | Enumerates local TrueNAS users via `midclt call user.query` and emits them with `WriteDiscoveredAccount`. |
| `CheckSshKey` | Checks whether `OldSshKey` is present in the user's TrueNAS `sshpubkey` attribute. |
| `ChangeSshKey` | Removes `OldSshKey` and/or adds `NewSshKey` via `midclt call user.update` (`sshpubkey`), updating both the TrueNAS DB and `~/.ssh/authorized_keys`. |
| `DiscoverAuthorizedKeys` | Lists all SSH public keys stored in the user's TrueNAS `sshpubkey` attribute via `WriteDiscoveredSshKey`. |
| `EnableAccount` | Unlocks the account via `midclt call user.update <id> '{"locked": false}'`. |
| `DisableAccount` | Locks the account via `midclt call user.update <id> '{"locked": true}'`. |
| `ElevateAccount` | Grants JIT privileges via `midclt call user.update`: `"sudo"` sets `sudo_commands: ["ALL"]`, `"sudo-nopasswd"` sets `sudo_commands_nopasswd: ["ALL"]`, and any other entry adds the named TrueNAS local group (e.g. `builtin_administrators`). |
| `DemoteAccount` | Reverses `ElevateAccount`: clears `sudo_commands` / `sudo_commands_nopasswd` or removes the named TrueNAS local group from the user's auxiliary groups. |

## Prerequisites

- SSH service enabled on TrueNAS SCALE (port 22 or custom `Port`).
- A TrueNAS service account (`FuncUserName`) with SSH login enabled and either:
  - Password or SSH key authentication (`FuncPassword` / `UserKey`) with `sudo` rights to run `/usr/bin/midclt`, `/usr/bin/python3`, and `/usr/bin/getent` (supports both `NOPASSWD` and password-prompted `sudo -S`), **or**
  - Direct `root` login with `DelegationPrefix` left empty.

## Deployment

1. Validate the script against your SPP appliance:
   `Test-SafeguardCustomPlatformScript -ScriptFile ./TrueNasScale.json`
2. Create a custom platform named **Truenas Scale** (or **TrueNAS SCALE**) and upload the script:
   `Import-SafeguardCustomPlatformScript -PlatformToEdit "Truenas Scale" -ScriptFile ./TrueNasScale.json`
3. Create an asset pointing to your TrueNAS SCALE host IP/FQDN, discover the SSH host key, and configure the service account.
4. Test with `Test-SafeguardAsset -ExtendedLogging`.
5. For JIT sudo or group elevation, set **JIT Privilege Group Membership** (`PrivilegeGroupMembershipList`) on managed accounts to `["sudo"]`, `["sudo-nopasswd"]`, and/or TrueNAS local group names such as `["builtin_administrators"]`.

## Parameters

| Parameter | Operations | Default | Description |
| --- | --- | --- | --- |
| `Port` | All | `22` | SSH port on the TrueNAS SCALE host. |
| `Timeout` | All | `20` | SSH connection timeout in seconds. |
| `DelegationPrefix` | All SSH ops | `sudo` | Privilege escalation prefix (`sudo` by default; leave empty if connecting as `root`). |
| `CheckHostKey` | All SSH ops | `true` | Enforce SSH host key verification. |
| `IncludeBuiltin` | `DiscoverAccounts` | `false` | When `true`, also emits built-in TrueNAS system accounts. |
| `PrivilegeGroupMembership` | `ElevateAccount`, `DemoteAccount` | — | Array of `"sudo"`, `"sudo-nopasswd"`, and/or TrueNAS local group names. |

## Related

- [SSH platform patterns](../../../docs/guides/ssh-platforms.md)
- [JIT elevation guide](../../../docs/guides/jit-elevation.md)
- [SSH batch mode example](../linux-ssh-batch-mode/README.md)
- [Testing and debugging](../../../docs/guides/testing-and-debugging.md)
