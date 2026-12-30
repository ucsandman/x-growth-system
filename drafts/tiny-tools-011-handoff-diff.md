# handoff-diff draft (tool 011, shipped Nov 23)

Post 1
I ship one tiny free micro-tool every Monday. Tool 011 is handoff-diff: it diffs two markdown context notes section by section, so you can see what changed between sessions instead of re-reading both notes.

Post 2
Agent sessions each leave a handoff note, and the next session inherits the previous one plus a fresh one. The notes are mostly identical, and the differences hide in the middle of long sections. A plain line diff shows every changed line but not which part of the session it belongs to.

Post 3
handoff-diff matches sections by their level-2 heading, then reports each as added, removed, changed, or unchanged, with line counts and sample changed lines for every changed section. One command, read-only against both files, Python 3.8 and up, no dependencies.

Post 4
Asking the agent to summarize the differences costs a model call and a round trip for a job that is pure text comparison. This is the boring version: one page, sections grouped by heading, changes counted and sampled. It pairs with handoff-note, which writes the notes, and context-merge, which combines the pile when there are too many to diff pairwise.

Post 5
What it will not do: no semantic comparison, no three-way merge, no word-level diffs. Two sections with the same heading but reworded text are reported as changed with their line counts, not judged equivalent, because judging meaning would make it a language model, not a tiny tool.

https://github.com/ucsandman/tiny-tools/blob/main/tools/011-handoff-diff/README.md
