# todo-scan draft (tool 007, shipped Nov 2)

Post 1
I ship one tiny free micro-tool every Monday. Tool 007 is todo-scan: it finds TODO, FIXME, XXX, and HACK markers in a codebase and reports them as a markdown list of file:line matches, with per-tag counts and a per-file table.

Post 2
Run it at the start of a session to see what the last session left unfinished, before you decide what to work on. Grep finds the markers, but grep gives you raw lines with no shape: no counts, no per-file summary, nothing you can paste into a session note.

Post 3
Matching is case-sensitive and whole-word, so "methodology" does not count but "TODO: fix this" does. Matches are capped at 500 by default, with an honest count of what was left out, and --tag reports only the tags you care about.

Post 4
Seven tools in and the rules hold. Python 3.8+, no dependencies, read-only, MIT licensed, no accounts, no telemetry, no upsell. Every tool gets run against a real input and verified before it ships.

Post 5
Small boring tools that do one thing well beat one big clever tool. That was the whole bet.

https://github.com/ucsandman/tiny-tools
