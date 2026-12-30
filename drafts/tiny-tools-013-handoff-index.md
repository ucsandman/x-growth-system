# handoff-index draft (tool 013, shipped Dec 7)

Post 1
I ship one tiny free micro-tool every week. Tool 013 is handoff-index: it builds a one-page index of a folder of markdown handoff notes, so one page tells you which note to open.

Post 2
After a few weeks of agent sessions you have a pile of notes, each named something hopeful like SESSION.md. Resuming work starts with finding the right one, and the only way to do that is opening each file and skimming it. By the twelfth note, the folder is a haystack and the note you need is the one whose filename tells you nothing.

Post 3
handoff-index reads every markdown file in a directory and builds one page: each note's title, date, word count, token estimate, and section headings, sorted newest first, followed by a per-note section list. Titles link to their files with relative paths, so the index works as a clickable table of contents. The token estimate is characters divided by four, and the total answers how much context you are carrying.

Post 4
The usual fix is a manual index file someone updates when they remember to, which means it is always out of date. This reads the folder as it is right now, so the index is never stale and costs nothing to regenerate. Read-only against the notes, no dependencies beyond Python 3.8 and up.

Post 5
What it will not do: search content, guess dates from file modification times, deduplicate, or rewrite notes. A note with no date in its text is listed as undated, because a file touched by a backup or a sync is not evidence of when the session happened.

https://github.com/ucsandman/tiny-tools/blob/main/tools/013-handoff-index
