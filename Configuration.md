# Configuration

CloudStaff creates `plugins/CloudStaff/config.yml` on first start. After editing it, run `/cloudstaff reload`.

## Settings

| Key | Purpose |
| --- | --- |
| `settings.prefix` | Prefix prepended to plugin messages; supports MiniMessage formatting |
| `settings.server-name` | Server name displayed on ban screens |
| `settings.default-reason` | Reason used when a punishment command omits an optional reason |
| `settings.timezone` | Time zone used in history timestamps; empty uses the server’s time zone |

## Punishments

- `punishments.broadcast-to-all`: broadcasts ban/kick events to all players when enabled.
- `punishments.appeal-text`: text displayed on ban screens.
- `punishments.muted-blocked-commands`: command roots muted players cannot use. Defaults include common private-message commands.

## Command history

- `commands.enabled`: enables command-history recording.
- `commands.keep-days`: number of days to retain records; set to `0` to disable purging.
- `commands.page-size`: results per `/cmdhistory` page. The plugin bounds this to 3–25.
- `commands.ignore`: command roots never recorded. Add every authentication, password, token, and private-message command used by your server’s plugins.
- Players with `cloudstaff.nolog` are excluded from command logging.

Command history may contain private arguments. Access is controlled by `cloudstaff.cmdhistory`; configure exclusions carefully.

## Freeze and staff chat

- `freeze.allowed-commands`: commands frozen players may still use.
- `staffchat.format`: MiniMessage format for staff messages. The `<player>` and `<message>` values are inserted as plain text.

## Data and permissions

SQLite data is stored in `plugins/CloudStaff/cloudstaff.db`. Back it up regularly. Permission nodes and command access are listed on the [Commands and Permissions](Commands-and-Permissions) page.
