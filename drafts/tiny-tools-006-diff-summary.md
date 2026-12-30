# diff-summary draft (tool 006, shipped Nov 2)

Post 1
I ship one tiny free micro-tool every Monday. Tool 006 is diff-summary: it turns a git diff into a readable markdown summary, totals, a per-file table of insertions and deletions, and the most telling added and removed lines per file.

Post 2
A raw git diff is the most honest record of what changed and the least skimmable. git diff --stat gives you counts but no content. Reading the full patch gives you content but no summary. This sits in between.

Post 3
It shows up to 10 distinct added and removed lines per file per side, most interesting first, and says how many more exist, so the sample is honest about the cut. Run it before you commit, paste it into a handoff note or PR description, or hand it to an agent so it can answer "what changed here" without burning the entire diff as context.

Post 4
Six tools in and the rules hold. Python 3.8+ and a git binary, no dependencies, read-only, MIT licensed, no accounts, no telemetry, no upsell. Every tool gets run against a real input and verified before it ships.

Post 5
Small boring tools that do one thing well beat one big clever tool. That was the whole bet.

https://github.com/ucsandman/tiny-tools
