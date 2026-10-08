# When Logs Rotate

log4j rolls `mirth.log` over when it reaches its size limit: the active file becomes an archive and every archive is renamed down one number (with OIE's shipped settings `.1` is the oldest). A file you are reading can therefore end up with another name, or be removed, while it is on screen.

The viewer never quietly follows a name to a different file. Each file in the list carries a fingerprint, and the engine refuses a request whose fingerprint no longer matches.

## The File on Screen Is Gone

When **Refresh list**, a page button or **Download** finds that the file on screen no longer exists under its name, the viewer says:

> mirth.log.5.zip no longer exists under that name: a log rollover renamed or removed it after you opened it. The page shown is kept so you can finish reading it, but it can't be paged or downloaded.

- The page, its highlights and the search results stay on screen.
- Paging, **Load latest lines** and Download are off until you open a file.
- If a file now has that name, the notice offers **Open the current mirth.log.5.zip**.
- Find on this page, Search all files and the file list keep working.

## Search Results

Search counts are a snapshot too. If a file rotates after the count, opening its group says "mirth.log.3.zip no longer exists under that name. Search again for current results." If the active file grows after the count, opening its group can show more lines than the count said.

## Very Short Rollover Windows

The 20 archives OIE keeps by default at 500 KB each are about 10 MB of history. On an engine that logs heavily they can cover only minutes, and files rotate under the viewer often. A larger rollover size in the engine's log4j settings gives more history and fewer surprises.

---
[← Searching](Searching) | [Next: Permissions and Auditing →](Permissions-and-Auditing)
