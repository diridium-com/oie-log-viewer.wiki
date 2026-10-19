# System Requirements

## Open Integration Engine Version

Version 1.1.0 is built for **Open Integration Engine 4.7.0**. The engine loads an extension only on the exact version it was built for, so each OIE release needs a build of its own. For OIE 4.6.0, use [version 1.0.0](https://github.com/diridium-com/oie-log-viewer/releases/tag/v1.0.0).

## Java Version

The plugin is built for Java 17 and runs on the engine's Java, 17 or 21.

## Web Administrator (Optional)

The viewer works from the Swing Administrator on its own. For the web administrator, the engine also needs the [Web Support plugin](https://github.com/gibson9583/oie-web-support-plugin), in a release for the same OIE version, which serves plugin web UIs. Installing the log viewer on an engine without a web administrator is safe: its web files are never loaded.

## Permissions (Optional)

The plugin has two permissions of its own, **View Log Files** and **Download Log Files**. On a stock OIE install every signed-in user has every permission, these included. With a role-based authorization controller such as [Role Based Access Control](https://github.com/diridium-com/role-based-access-control), grant them per role. See [Permissions and Auditing](Permissions-and-Auditing).

## Log Configuration

The viewer reads the engine's running log4j configuration and lists the files its file and rolling-file appenders write: the active file, and the archives its rollover pattern names, in the pattern's directory or in folders the pattern names by date.

| Archive | In the viewer |
|---|---|
| `.zip` or `.gz`, or not compressed | Paged, searched and downloaded |
| `.bz2`, `.xz`, `.zst` and other compressions | Listed and downloaded, not paged |
| Written in UTF-16 or UTF-32 | Listed and downloaded, not paged |

OIE's shipped settings roll `mirth.log` into `mirth.log.N.zip` archives, which the viewer reads as they are.

## Operating System

Tested on Linux engines. Windows engines have not been tested.

---
[← Home](Home) | [Next: Viewing Logs →](Viewing-Logs)
