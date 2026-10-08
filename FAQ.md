# Frequently Asked Questions

**Q: Can the viewer follow the log as it is written?**

A: No. The active file is a snapshot until you press **Load latest lines**, because every read is an audited request on the engine. The engine's own Server Log tab shows the live log.

---

**Q: Does the viewer change the log files?**

A: No. The plugin only reads them. It never writes, renames or deletes a file.

---

**Q: Why can't I pick which files to search?**

A: A search covers all files or the file on screen. At the sizes OIE keeps that is quick (counting the matching lines in 15 MB of logs took about half a second), and nothing more is read until you open a file's group. If very large logs become common, the narrowing to add would be a time range rather than a file checklist.

---

**Q: Why does search use Java regular expressions but the web administrator's Find box JavaScript ones?**

A: Search runs on the engine, which is Java, and the engine also highlights the matches with the same expression, so what is highlighted is exactly what matched. The web administrator's Find on this page box belongs to its editor and only searches the page in the browser.

---

**Q: Why is a role limited to specific channels refused?**

A: A log file contains lines from every channel, and lines cannot be tied to a channel reliably: stack traces, server-wide messages and thread names get in the way. Showing such a role part of the log would still show other channels' data, so it is refused.

---

**Q: What does the event log record?**

A: Every request, with its parameters: the file, the position, the search text word for word. See [Permissions and Auditing](Permissions-and-Auditing).

---

**Q: Does it handle archives that log4j keeps in date folders?**

A: Yes. With a rollover pattern such as `logs/$${date:yyyy-MM}/app-%i.log.gz`, the viewer lists the archives in each folder by their folder and name. It enters only real folders whose names have the pattern's shape, newest first, up to 500 at each folder level.

---

**Q: Does it hold whole files in memory?**

A: Not on the engine: pages are at most 256 KB, searches read a line at a time, and downloads stream from the file. The web administrator's download is the exception: the browser keeps the whole file in memory before saving it.

---

**Q: Does it work on Windows engines?**

A: It is built to, but it has only been tested on Linux engines so far.

---
[← Troubleshooting](Troubleshooting) | [Next: Quick Reference →](Quick-Reference)
