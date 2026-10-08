# Permissions and Auditing

Log files are server-wide and can contain patient data from any channel, so the plugin has permissions of its own.

| Permission | Allows |
|---|---|
| View Log Files | Listing, reading and searching log files |
| Download Log Files | Downloading whole log files |

- On a stock OIE install every signed-in user has every permission, these two included.
- With a role-based authorization controller, such as [Role Based Access Control](https://github.com/diridium-com/role-based-access-control), grant them per role. Both administrators hide the viewer from roles without View Log Files and the Download button from roles without Download Log Files, and the engine refuses the operations either way.
- Download Log Files on its own is no use: the Download button is inside the viewer, which needs View Log Files. Grant both.
- **Roles limited to specific channels are refused outright.** Lines in a log cannot be tied to a channel reliably (stack traces, server-wide lines), so such a role sees: "You do not have access to log files. Your role needs the View Log Files permission and must not be limited to specific channels."

## The Event Log

Every request is recorded in the engine's event log with its parameters: listing the files, each page read, each search and count, each download.

- Search text is recorded word for word, so anyone who can view events can read it.
- Search text also travels in the request URL, so an HTTP access log on a proxy in front of the engine would record it too.
- The engine writes the event before the plugin runs, so a request the plugin then refuses (a channel-limited role, a rotated file, a busy engine) is still recorded as successful.

---
[← When Logs Rotate](When-Logs-Rotate) | [Next: Limits →](Limits)
