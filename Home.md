# CloudStaff

CloudStaff is a staff moderation plugin for Paper servers. It helps staff manage punishments, review player histories, and coordinate in game.

## Features

- Permanent and timed bans and mutes
- Unban and unmute tools
- Kicks and warnings
- Punishment history and searchable command history
- Private staff chat
- Vanish, with visibility controls for other staff
- Freeze and unfreeze tools
- SQLite storage for punishment and command records
- Configurable messages, logging retention, and excluded commands

## Documentation

- [Commands and Permissions](Commands-and-Permissions)
- [Configuration](Configuration)

## Requirements

- Paper 26.3 or newer
- Java 25

The plugin declares its SQLite JDBC library and Paper downloads it when the plugin is loaded.

## Installation

1. Download `CloudStaff.jar` from the project’s Releases page.
2. Place it in the server’s `plugins/` folder.
3. Start or restart the server.
4. Edit `plugins/CloudStaff/config.yml` to customize the plugin.

Punishments and command history are stored in `plugins/CloudStaff/cloudstaff.db`. Back up this file before making changes to it.