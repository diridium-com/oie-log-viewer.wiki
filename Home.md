# OIE Log Viewer

**Version 1.1.0** | **For Open Integration Engine 4.7.0**

OIE Log Viewer lets administrators view, page through, search and download the engine's `mirth.log` and its rotated archives from the Administrator, without OS access to the engine host. It works in both the Swing Administrator and the OIE web administrator, from one engine plugin.

Reading an engine's log usually means a shell or remote desktop on the host, and handing that out to everyone who troubleshoots channels. The log viewer puts the logs behind two permissions of their own instead, and the engine records every request in its event log.

<img src="images/1.png" alt="The Swing viewer: the file list, a page of mirth.log.8.zip with the search match highlighted, and the search results by file" width="800">

<img src="images/2.png" alt="The web administrator's Log Files view: a page of mirth.log.8.zip with the search match highlighted, and the search results" width="800">

## Key Features

- **Finds the logs itself**: from the engine's own log4j configuration, the active `mirth.log` and its rotated `.zip` or `.gz` archives, including archives kept in folders named by date. Newest first. Nobody types a path, and the engine never accepts one from a client.

- **Pages of 1,000 lines**: with line numbers and a position such as "Lines 2,001-3,000 of 11,905". The active file opens on its newest lines, an archive on its first.

- **Line ends as written**: LF, CRLF and the lone CR between HL7 segments each end a line, so segments are never run together. Word wrap and a special-characters view are a click away, control characters and unreadable bytes show as visible symbols, and copying gives the text with its line ends as written.

- **Search all files**: counts the matching lines in each file first, then shows a file's lines when you open it, 1,000 at a time. Plain text or Java regular expressions, run on the engine within fixed limits, with the matches highlighted on the page shown.

- **Find on this page**: a quick look within the lines on screen.

- **Download**: any file exactly as it is on disk; an archive downloads as its zip.

- **Engine time**: times are shown in the engine's time zone, and the viewer says which.

- **Clear about rotation**: the active file is a snapshot until you load the latest lines, and if a rollover renames or removes the file you are reading, the viewer says so instead of quietly showing a different file.

## Where to Find It

| Administrator | Entry |
|---|---|
| Swing Administrator | **Other** task pane, **View Log Files** |
| Web administrator | **Log Files**, under **Monitor** |

## License

OIE Log Viewer is released under the Mozilla Public License, Version 2.0 (MPL-2.0): https://www.mozilla.org/en-US/MPL/2.0/

Developed with the moral support of Finnegan the dog.

## Version Information

| Attribute | Value |
|-----------|-------|
| Plugin Version | 1.1.0 |
| OIE Version | 4.7.0 |
| Java Version | 17 or 21 |
| Web Administrator | Needs the Web Support plugin on the engine, in a release for the same OIE version |
| Maintainer | Diridium Technologies Inc. |

---
[Next: System Requirements →](System-Requirements)
