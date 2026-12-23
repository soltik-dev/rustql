# Privacy policy

*Last updated: 23 December 2026*

RustQL has no accounts, no telemetry, no analytics and no advertising. Its
authors receive no data from the application.

This program will not transfer any information to other networked systems
unless specifically requested by the user or the person installing or
operating it.

## Connections

RustQL only connects to the database servers you tell it to. It sends them
what the connection needs (your user name, your password, the queries you run
and the changes you save), and PostgreSQL servers also receive the name
"RustQL" as the application name. What those servers record is up to whoever
runs them.

## What is stored on your computer

- **Passwords** you choose to save go to the system keyring: Credential Manager
  on Windows, Keychain on macOS and the Secret Service (GNOME Keyring, KWallet
  and others) on Linux.
- **Everything else** is in plain JSON files in the `rustql` configuration
  folder: connection details without the password, settings, favourite tables,
  the filters used in each table, and the text of the SQL tabs. If you write
  sensitive data in a query or a filter, it is stored there too.

| System | Folder |
|---|---|
| Windows | `%APPDATA%\rustql` |
| macOS | `~/Library/Application Support/rustql` |
| Linux | `~/.config/rustql` |

Files you export are saved only where you choose.

Uninstalling RustQL keeps this folder and the saved passwords. To remove them,
delete the connections in RustQL before uninstalling it, and then delete the
folder.

## Downloads

The packages are downloaded from GitHub and COPR, which have their own privacy
policies. RustQL does not check for updates.

## Changes

If a future version sends or stores anything else, this page will say so
before that version is published. Its history is in the
[repository](https://github.com/soltik-dev/rustql/commits/main/PRIVACY.md).

Questions: [open an issue](https://github.com/soltik-dev/rustql/issues).
