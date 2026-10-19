# Troubleshooting

## The Viewer Is Not in the Menu

**Symptom:** no **View Log Files** in the Swing Administrator's Other pane, or no **Log Files** under Monitor in the web administrator.

| Cause | Solution |
|-------|----------|
| The role lacks View Log Files | Grant it (see [Permissions and Auditing](Permissions-and-Auditing)) |
| The engine was not restarted after installing | Restart the engine |
| Web administrator only: no Web Support plugin on the engine | Install the [Web Support plugin](https://github.com/gibson9583/oie-web-support-plugin) |
| The engine is not OIE 4.7.0 | The engine loads the plugin only on the version it was built for. For 4.6.0, use version 1.0.0 |

## Messages in the Viewer

| Message | What it means |
|---------|---------------|
| "You do not have access to log files. Your role needs the View Log Files permission and must not be limited to specific channels." | The role lacks View Log Files, or is limited to specific channels |
| "... no longer exists under that name ..." | A rollover renamed or removed the file on screen; see [When Logs Rotate](When-Logs-Rotate) |
| "Two log searches are already running on the engine ..." or "Four log pages are already being read on the engine ..." | The engine's limit on work at once; try again when one finishes |
| "This page of ... is more than 1 GiB into the archive's uncompressed content, too far to page to." | Search the archive instead, or download it |
| "The search can't get past this point within its time limit ..." | A very long line or a pattern that backtracks; try a simpler pattern |
| "The pattern repeats too many times ..." | Nested repeat counts, such as `{1000}` inside `{1000}`, multiply to more than 100,000; use smaller counts |
| "Comments mode, (?x), is not supported in log searches." | Remove `(?x)` from the pattern |
| "The download stopped before the whole file arrived, so nothing was saved. Try again." | The connection dropped, or the active file was cut while it was being downloaded |
| A file greyed out in the list | The viewer cannot page it (unsupported compression or charset); download it instead |
| A warning under the file list | Something the engine could not list: an unreadable folder or file, or more than 500 files or folders |

## Web Administrator Only

| Symptom | Solution |
|---------|----------|
| "The full editor did not load, so this page is shown as plain text ..." | Reload the page; the editor the web administrator provides did not load in time |

---
[← Limits](Limits) | [Next: FAQ →](FAQ)
