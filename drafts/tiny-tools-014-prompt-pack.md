# prompt-pack draft (tool 014, shipped Dec 14)

Post 1
I ship one tiny free micro-tool every week. Tool 014 is prompt-pack: it packs exactly the files you chose into one markdown prompt bundle, with a token estimate and an optional budget check before you send it.

Post 2
Pasting files one at a time loses paths and order. Pointing an agent at a whole repo gives it everything including the noise. prompt-pack is the middle option: these files, in this order, and nothing else.

Post 3
Each file gets a path heading and a fenced code block. The fence is one backtick longer than the longest backtick run inside the file, minimum three, so a file containing markdown fences cannot break out of its block. Directories are walked recursively, files are deduplicated and sorted by path, and binary files and files over 1 MB are skipped with a note.

Post 4
The header reports file count, total bytes, and the token estimate, which is bytes divided by 4, rounded up. That is a rough planning number, not a tokenizer, so treat it as plus or minus 20%. With --budget, it still prints the bundle and exits 2 if you are over, so you can see what you are over on.

Post 5
What it will not do: respect gitignore, follow symlinked directories, or guess language tags beyond a fixed extension map. Use --include and --exclude to shape the set. Exclude wins over include.

https://github.com/ucsandman/tiny-tools/blob/main/tools/014-prompt-pack/README.md
