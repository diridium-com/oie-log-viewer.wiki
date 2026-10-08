# Searching

**Search all files...** runs a search on the engine across every listed log file, or only the file on screen.

| Field | Meaning |
|---|---|
| Search for | Plain text, or a regular expression with **Java regular expression** ticked. Up to 1,000 characters. |
| Match case | Off by default. Case-insensitive search folds accented letters too. |
| Search in | **All files**, or **This file** (the file on screen) |

Regular expressions here are Java's (`java.util.regex`), not JavaScript's, because the engine runs them. They are matched one line at a time, so `^` and `$` are a line's start and end and a match never spans a line end. A pattern whose nested repeat counts multiply to more than 100,000, such as `(?:a{1000}){1000}`, is refused, and so is comments mode, `(?x)`.

## Counts First, Then Lines

A search first counts the matching lines in each file and shows one collapsed group per file with its count. Nothing more is read until you open a group.

- Opening a group shows its first 1,000 matching lines; the last row loads the next ones ("1,000 of 1,097 shown. Click to show the next 97.").
- Click a line (double-click in Swing; Enter in both) to open its file at the match. The page shows the search's matches highlighted, with the one you picked selected.
- **Close** (web) or **Close results** (Swing) closes the results and removes the highlights.
- Clicking the results title reopens the search dialog with the same search.

## Highlights

While the results are open, every page the viewer reads carries the search, and the engine marks the matches with the same Java expression. Highlighting stops early in three cases, and the status line says which:

- "Only the first 5,000 matches on this page are highlighted."
- "Highlighting reached its 2-second limit, so only part of this page is highlighted."
- "The search pattern is too complex for a line on this page, so only part of it is highlighted."

## Time Limit

One search request runs for at most 15 seconds on the engine. A count stopped by the limit offers **Count the rest**, which carries on from where it stopped; a file's group offers a row to load more or keep searching. When a continuation cannot get any further, the viewer says "The search can't get past this point within its time limit (a very long line or a complex pattern). Try a simpler pattern."

## Two at a Time

The engine runs at most two searches at once. A third is refused straight away: "Two log searches are already running on the engine, which is as many as it allows at once. A search can take up to 15 seconds. Try again when one finishes."

## Very Long Lines

A line longer than 1 MB is searched in 1 MB pieces, and the result says so. A match spanning two pieces is not found.

---
[← Viewing Logs](Viewing-Logs) | [Next: When Logs Rotate →](When-Logs-Rotate)
