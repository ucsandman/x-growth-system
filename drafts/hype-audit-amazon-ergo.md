# hype-audit-amazon-ergo draft (audit 2026-12-02, verdict overstated)

Post 1
Amazon says Ergo is "the most capable open-weight model on day one." I audited the claim. Verdict: overstated. It is the best American open model. It is not the best open model.

Post 2
What checks out: Ergo is real, 1.1 trillion parameters with 55 billion active per token, a 1 million token context window, and weights anyone can download from Hugging Face. On the independent Artificial Analysis index it scores 38, the top US open-weights model, 7 points ahead of the next American model. On DeepSWE it scores 74.2 percent, ahead of Claude Opus 5.5 at 71.3 and GPT-6 Astra at 71.2.

Post 3
The catch is the unqualified claim. Kimi K3.1 Pro scores 47 on the same independent index, 9 points ahead of Ergo. In Amazon's own 12-row benchmark table Ergo leads on 4 rows, three of them internal FMR-Bench rows nobody outside Amazon can run, plus FrontierSWE v2 at 31.5 to 29.3. Kimi leads on the other 8 public rows, including Terminal-Bench 4.0 at 63.3 to 46.2.

Post 4
The speed headline needs the same narrowing. The 2,200 tokens per second figure is Turbo mode on the Trainium3SR chip, still in limited preview with no pricing announced. The generally available speed is 400-plus tokens per second on Trainium3 through Bedrock, at $1 per million input tokens and $3 per million output. Ergo also burns about 139,000 output tokens per index task while GPT-6.1 Terra reaches the same score of 38 with about 11,000. And the open-weights license has a revenue gate: providers with combined gross revenue above $20 million over any consecutive 12-month period need a separate written agreement with Amazon before offering Ergo as a service.

Post 5
A fairer headline: Amazon shipped its first homegrown open-weights frontier model and the best American one on day one. That was true and impressive. It did not need the unqualified version.

https://github.com/ucsandman/hype-audit/blob/main/audits/2026-12-02-amazon-ergo.md
