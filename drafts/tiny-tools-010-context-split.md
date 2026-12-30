# context-split draft (tool 010, shipped Nov 16)

Post 1
I ship one tiny free micro-tool every Monday. Tool 010 is context-split: it cuts one long markdown note into numbered chunk files, each under a token budget, so you can feed the parts one at a time.

Post 2
Merged context notes grow past what a single paste, a single tool call, or a single model turn accepts. Cutting by hand means guessing where the token boundary falls and losing track of which part went where.

Post 3
It splits at heading boundaries first, then paragraph boundaries, and only splits between words when a single paragraph is bigger than the budget. Joining the chunk bodies back together reproduces the original note exactly. Nothing added, removed, or reworded.

Post 4
One command, no dependencies, default budget around 4000 tokens. Each chunk is labeled with its position and a rough token count, so pasted parts stay identifiable. It pairs with context-merge, which combines notes, and context-tail, which trims one note to a budget.

Post 5
No real tokenizer, the estimate is characters divided by four, which is accurate enough to size chunks and keeps the tool dependency free. No reordering, no summarising, no overlap. A split that edits is a different job.

https://github.com/ucsandman/tiny-tools
