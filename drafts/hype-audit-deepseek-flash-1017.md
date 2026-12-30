# hype-audit-deepseek-flash-1017 draft

Post 1
DeepSeek claims V4.1-Flash-1017 is a Pareto improvement in performance and cost over the previous version. I audited the claim against public benchmarks and price tables. Verdict: mostly true.

Post 2
The real part: all 11 benchmarks in DeepSeek's own table moved up against the September V4.1-Flash. Terminal-Bench 4.0 went from 31.2 to 42.3, DeepSWE v1.1 from 74.2 to 77.0. Same per-token price, same model name, and the weights shipped the same day under an MIT license.

Post 3
Independent evidence points the same direction. The Artificial Analysis Intelligence Index lists 1017 at 45, tied with GLM-5.3 and one point behind MiMo-V2.6-Pro at 46. DeepSeek's own cost chart puts it at just under $0.20 per DeepSWE task at its top setting, against about $0.50 for the previous version.

Post 4
The soft parts: every benchmark number is DeepSeek's own, with no independent rerun yet. The viral shorthand, that it beats Opus 5, rests on one row of that table. Opus 5 still leads on four of the six agent and coding rows transcribed, including Terminal-Bench 4.0 at 51.8 to 42.3.

Post 5
And the cost improvement is measured against September, not July. July output pricing was $0.28 per million output tokens, while 1017 charges $0.60 off-peak and $1.20 at peak. Same name also meant no pin, so the old model names now serve 1017 too. Genuine upgrade at the same price, with the fine print doing real work.

https://github.com/ucsandman/hype-audit/blob/main/audits/2026-10-21-deepseek-flash-1017-pareto-claim.md
