# context-merge draft (tool 009, shipped Nov 9)

Post 1
I ship one tiny free micro-tool every Monday. Tool 009 is context-merge: it takes the pile of markdown handoff notes your agent sessions leave behind and merges them into one deduplicated note.

Post 2
Context notes compound. The first session writes one, the second writes another, and by the fourth the agent is reading three overlapping documents and paying for the same paragraph three times. Deleting the older notes loses the one paragraph that only exists in the old file.

Post 3
It matches sections by their level-2 heading, drops identical sections as duplicates, and keeps sections that share a heading but differ side by side with a source line naming which file each version came from. Nothing is lost, the conflicts stay visible.

Post 4
One command, read-only against your files, Python 3.8+, no dependencies. It pairs with handoff-note, which writes the notes, and context-tail, which trims one note to a budget: capture, combine, trim.

Post 5
No semantic merging, no reordering, no editing the bodies, no conflict resolution. When two versions disagree, both are kept and the human decides which one wins. That restraint is the whole point.

https://github.com/ucsandman/tiny-tools
