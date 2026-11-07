# Commands and Permissions

Moderation and staff-tool permissions default to operators (`default: op`). Assign individual nodes or groups with a permission manager such as LuckPerms. The help command is available to everyone and only lists commands the sender has permission to use.

## Commands

| Command | Description | Permission |
| --- | --- | --- |
| `/cloudstaff help` (alias: `/cs help`) | Show available CloudStaff commands and permissions | None; lists commands available to you |
| `/cloudstaff reload` (alias: `/cs reload`) | Reload CloudStaff configuration | `cloudstaff.admin` |
| `/ban <player> [reason]` | Permanently ban a player | `cloudstaff.ban` |
| `/tempban <player> <duration> [reason]` | Ban for a limited time | `cloudstaff.ban` |
| `/unban <player>` | Lift a ban | `cloudstaff.ban` |
| `/mute <player> [reason]` | Mute a player permanently | `cloudstaff.mute` |
| `/tempmute <player> <duration> [reason]` | Mute for a limited time | `cloudstaff.mute` |
| `/unmute <player>` | Lift a mute | `cloudstaff.mute` |
| `/kick <player> [reason]` | Remove a player from the server | `cloudstaff.kick` |
| `/warn <player> <reason>` | Warn a player | `cloudstaff.warn` |
| `/history <player>` | View up to 100 recent punishments | `cloudstaff.history` |
| `/cmdhistory <player> [word] [page]` | Search a player’s logged commands | `cloudstaff.cmdhistory` |
| `/staffchat [message]` | Toggle staff chat or send a staff-only message; alias `/sc` | `cloudstaff.staffchat` |
| `/vanish` | Toggle vanish; alias `/v` | `cloudstaff.vanish` |
| `/freeze <player>` | Freeze or unfreeze an online player | `cloudstaff.freeze` |

Timed punishments accept seconds, minutes, hours, days, weeks, and 30-day months. Examples: `30m`, `2h`, `7d`, `1w`, `1mo`, `1d12h`.

## Additional permissions

| Permission | Default | Effect |
| --- | --- | --- |
| `cloudstaff.vanish.see` | Operators | Can see staff who are vanished |
| `cloudstaff.notify` | Operators | Receives punishment and freeze alerts |
| `cloudstaff.exempt` | Operators | Exempt from punishment and freeze checks for online targets, unless the staff member has `cloudstaff.admin` |
| `cloudstaff.nolog` | Nobody | Excludes the player’s commands from command history |
| `cloudstaff.admin` | Operators | Can reload configuration and bypass the exemption check |

Grant `cloudstaff.admin` only to trusted administrators.

## LuckPerms example

Create a moderator group and grant a selection of tools:

```text
/lp creategroup moderator
/lp group moderator permission set cloudstaff.ban true
/lp group moderator permission set cloudstaff.mute true
/lp group moderator permission set cloudstaff.kick true
/lp group moderator permission set cloudstaff.warn true
/lp group moderator permission set cloudstaff.history true
/lp group moderator permission set cloudstaff.staffchat true
/lp group moderator permission set cloudstaff.freeze true
/lp user PlayerName parent add moderator
```

The group name is customizable. Add only the permissions that role should have.

## Freeze behavior

Frozen players cannot move, interact, break or place blocks, drop items, or deal damage. They can look around and use commands in `freeze.allowed-commands`, which defaults to `msg`, `r`, and `reply`. Running `/freeze <player>` again unfreezes them.