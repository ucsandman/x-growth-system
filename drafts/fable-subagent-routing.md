# fable-subagent-routing draft

Post 1
In June one workflow line with no model pinned spawned 110 copies of Fable. The run ate my entire five-hour usage window by itself. Name the model on every spawn. That one rule would have saved the whole window.

Post 2
My harness treats Fable like the person running the job, not doing it. Fable plans, decides, reviews. Opus owns the big chunks. Sonnet writes code once the decision is made. Haiku looks things up. Delegation only goes down.

Post 3
Measured across 86 spawns, the median costs: Haiku scout 17,533 tokens, Sonnet implementer 493,723, Opus owner 2,115,498. All of that output stays in the worker's context, which gets thrown away when it finishes. Fable only reads the footer: what changed, the exact command that verified it, what it did not check.

Post 4
I tried to enforce this with a hook that blocked Fable from hands-on work. Its log hit 1,046 events, 714 of them overrides, and it denied 266 shell commands, including npm test and a read-only grep. A hard block in the middle of a task gets probed, not obeyed. I took it out on September 6. The hook now briefs the economics once up front and rewrites on the way through. It denies nothing.

Post 5
Delegate by size, not by principle. Under about ten tool calls, do it inline. And measure your own arrival cost first, mine will not match yours.

https://www.practicalsystems.io/blog/fable-opus-sonnet-claude-code-subagent-routing
