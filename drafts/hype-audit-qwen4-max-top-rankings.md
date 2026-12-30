# hype-audit-qwen4-max draft (audit 2026-11-25, verdict overstated)

Post 1
Alibaba says Qwen4-Max "achieves top rankings across leading benchmarks." I audited the claim. Verdict: overstated. The model is real and cheap. The rankings are not what the headline says.

Post 2
What checks out: on Alibaba's own chart it beats Claude Opus 5.5 on DeepSWE v1.1 (75.7 to 74.1), Terminal-Bench 4.0 (48.5 to 44.2), and Agents' Last Exam v1.1 (46.7 to 41.5). It beats its predecessor on all 16 shared benchmarks. And the price is a real event: $1.50 per million input tokens and $4.50 per million output, roughly a tenth of the leading Western frontier list prices.

Post 3
The catch is the independent composites. Artificial Analysis scores it 43 on its Intelligence Index, 38th of 81 models, below the median of 44 for its price tier. Opus 5.5 scores 59, Gemini 4 Carbon 60, Fable 5.2 65, and the open-weight Kimi K3.1 Pro 46. It is 14th on Agent Arena and 42nd of 218 on BenchLM.

Post 4
Even on Alibaba's own sixteen benchmarks, Qwen4-Max leads on 4 while Opus 5.5 leads on 7. The headline's strongest supporting number comes from Work360, an evaluation Alibaba built for this launch that compares Qwen4-Max only against its predecessor. And the model ships API-only with no weights released, so the rankings cannot be independently reproduced outside Alibaba's API.

Post 5
A fairer headline: Alibaba shipped a strong, cheap coding model that ranks in the top ten on web development boards and mid-pack on general intelligence composites. The price is the honest story here, and it did not need the ranking claim to be one.

https://github.com/ucsandman/hype-audit/blob/main/audits/2026-11-25-qwen4-max.md
