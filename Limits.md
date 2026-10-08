# Limits

Searches and page reads run on the engine, alongside your channels, within fixed bounds.

| Limit | Value | What happens past it |
|---|---|---|
| Searches at once, engine-wide | 2 | The next is refused straight away and says why |
| Page reads at once, engine-wide | 4 | The next is refused straight away and says why |
| One search request | 15 seconds | Count the rest, or a row to keep searching |
| Highlighting one page | 2 seconds, 5,000 matches | The rest of the page is not highlighted; the status line says why |
| Matches returned per request | 1,000 | The next 1,000 load on request |
| Search text | 1,000 characters | The web administrator cuts longer text and says so; the engine refuses it from Swing |
| Repeat counts in a regular expression | Nested counts multiplying to 100,000 | The search is refused and says why |
| A page | 1,000 lines, 256 KB | A run of very long lines makes a shorter page |
| A searched line | 1 MB pieces | A match spanning two pieces is not found; the result says so |
| Line numbers | Pages within the first 64 MB of an uncompressed file; an archive throughout | The position is shown in bytes |
| Paging into an archive | 1 GiB of uncompressed content | Refused; searching and downloading the archive still work |
| Files listed | 500, newest first | The oldest are left out, with a warning |
| Folders read for date-folder archives | 500 at each folder level, newest first | Older folders are left out, with a warning |

---
[← Permissions and Auditing](Permissions-and-Auditing) | [Next: Troubleshooting →](Troubleshooting)
