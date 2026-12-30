# hype-audit-ripple-65b-us-open-weight-sota draft

Post 1
Ricursive says Ripple-65B Preview is U.S. open-weight SOTA on agentic coding: 80.52 on TerminalBench 2.1, ahead of a 501B model. I audited the claim. Verdict: overstated. The score is real. The SOTA story is thinner than the headline.

Post 2
What checks out: the weights are public under Apache 2.0, it is a 65B dense model trained from scratch on 12 trillion tokens, and it leads its own table on SWE-bench Pro v2.0 Hard too, 79.1 against 76.5 for Beam. OpenRouter lists it at $0.20 per million input tokens.

Post 3
The catch is the margin. 0.4 points over Beam on TerminalBench 2.1, on a self-reported score no independent party has reproduced a week after release. Ripple leads 3 of the 22 rows in its own comparison table. Beam leads five coding and agent tests.

Post 4
And the size framing is backwards. Beam is a mixture of experts with about 23 billion active parameters, so the dense 65B Ripple activates more per token than every model it is compared with. The advertised 1M context is 16,384 tokens on the hosted endpoint.

Post 5
The "U.S." qualifier does the quiet work. It excludes DeepSeek and Qwen, so this is the best American open-weight model, not the best open-weight model. Something real underneath, but the leaderboard still needs an independent referee.

https://github.com/ucsandman/hype-audit/blob/main/audits/2026-11-11-ripple-65b-us-open-weight-sota.md
