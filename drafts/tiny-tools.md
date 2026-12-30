# tiny-tools draft

Post 1
I ship one tiny free micro-tool every Monday. Tool 004 landed this week: context-tail trims a log or session transcript down to a token budget.

Post 2
It keeps the most recent lines that fit, then prepends a labeled marker showing exactly what got cut. Eyeballing a log blows the budget or loses the error you were debugging. This does the boring job.

Post 3
Default budget is 20,000 tokens. Python 3.8+, no dependencies, read-only unless you pass -o. No mid-line truncation, no "smart" line picking, and the token count is a 4-chars-per-token estimate rather than a real tokenizer.

Post 4
Four tools in and the rules are doing the work: if it needs a config file, it is too big. MIT licensed, no accounts, no telemetry, no upsell. Every tool runs against a real input and gets verified before it ships.

Post 5
Small boring tools that do one thing well beat one big clever tool. That was the whole bet.

https://github.com/ucsandman/tiny-tools
