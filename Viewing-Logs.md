# Viewing Logs

## The File List

The list on the left shows every log file the engine's log4j configuration writes, newest first, with its size. The active file is tagged **active**. An archive kept in a folder named by date shows its folder, for example `2026-10-06-1630/mirth.log.5.zip`; when the name does not fit, the start of the folder is cut, so the part that tells folders apart stays visible. Hover over a file for its size and its modification time in engine time.

- **Refresh list** reads the list again. The engine never pushes changes to the viewer.
- A file the viewer cannot page, such as an archive in an unsupported compression, is greyed out with a note saying why. It can still be downloaded.
- Anything the engine could not list (a folder it cannot read, a file whose details it cannot read) is named in a warning under the list.
- The list can be hidden to give the page more room: **Files** in the web administrator, the divider's arrows in Swing.

## Pages

A page is 1,000 lines, fewer when lines are very long (a page is at most 256 KB). **First page**, **Previous page**, **Next page** and **Last page** move through the file. The status line under the viewer says where the page is, for example "Lines 2,001-3,000 of 11,905 · end of file", and gives the file's charset, size and the engine's time zone.

Line numbers count LF, CRLF and a lone CR each as one line end, the same rule search uses, so a search result's line number is the line the viewer shows. An archive is numbered throughout. An uncompressed file is numbered for pages within its first 64 MB; past that, the position is shown in bytes.

## The Active File Is a Snapshot

The active `mirth.log` keeps growing, but the page on screen does not change by itself. A strip above the viewer says when it was read, for example "Snapshot of mirth.log taken at 09:30:05 (engine time). It does not update by itself."

- **Load latest lines** reads the end of the file again.
- At the end of the snapshot, **Next page** and **Last page** are off: "This is the end of the snapshot. Load latest lines shows anything written since."

There is no live-tail mode: every read is an audited request. The engine's Server Log tab shows the live log.

## Word Wrap and Special Characters

- **Word wrap** wraps long lines at the edge of the viewer; off, they scroll sideways.
- **Show special characters** shows each line's terminator (CR, LF or CR LF), tabs and spaces. In Swing, hovering over a character shows its code point.

Characters that cannot be shown as text always appear as visible symbols, one for one: control characters as their Unicode control pictures (such as the VT and FS around an MLLP frame), and bytes that are not valid in the file's charset as U+FFFD.

## Find on This Page

**Find on this page...** (Ctrl+F, Cmd+F on macOS) looks within the page on screen, up to 1,000 lines, without asking the engine. To search every file, use [Search All Files](Searching).

- **Swing**: Find next, Find previous and Mark all, with Match case and Java regular expressions. A regular expression gets 2 seconds on the page: "The expression took too long on this page." An invalid one says so.
- **Web administrator**: the editor's own find box. Its regular expressions are JavaScript's.

## Copying

Copying from the viewer, with the keyboard or the right-click menu, gives the page's text with its line ends as they are in the file, in both display modes, without the CR and LF labels special characters adds.

## Downloading

**Download...** (Swing) or **Download** (web administrator) saves the file on screen exactly as it is on disk: an archive as its zip, the active file up to its length when the download started. It needs the **Download Log Files** permission.

- An archive in a date folder is saved as `2026-10-06-1630_mirth.log.5.zip`, since a file name cannot hold a slash.
- If a download stops before the whole file arrives, nothing is saved: "The download stopped before the whole file arrived, so nothing was saved. Try again."
- Swing shows progress against the size the engine sends and can cancel. Closing the viewer during a download asks first.
- The web administrator keeps the whole file in browser memory before saving it.

---
[← System Requirements](System-Requirements) | [Next: Searching →](Searching)
