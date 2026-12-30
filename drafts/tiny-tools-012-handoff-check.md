# handoff-check draft (tool 012, shipped Dec 7)

Post 1
I ship one tiny free micro-tool every week. Tool 012 is handoff-check: it checks whether a markdown handoff note is still true, before you resume a session from it.

Post 2
A handoff note is a snapshot. It names the files that matter, the commits that landed, and the state the session ended in. A week later the repo has moved, and resuming from a stale note means chasing files that no longer exist or re-doing work that already landed. Usually you find out mid-session, which costs the exact time the note was supposed to save.

Post 3
handoff-check reads the note and pulls out every file path and commit hash it mentions. It verifies each file still exists, whether it is clean or modified, and whether it changed since the note was written. It checks each commit hash with git cat-file, so a rebased-away commit shows up as missing. The report groups everything into stale, untracked, still current, and could-not-check, with a reason on every stale line.

Post 4
It is read-only against the note and the repo, always. No dependencies beyond Python 3.8 and up and git. Exit status is 0 if the note is fully current, 1 if anything is stale or could not be checked, 2 if the note is missing or the repo is not a git repo, so it can gate a resume script.

Post 5
What it will not do: judge the note's advice, check branches or remotes, or fix the note. A file can be current and the plan built on it can still be wrong. Judging a plan would make it a language model, not a tiny tool.

https://github.com/ucsandman/tiny-tools/blob/main/tools/012-handoff-check
