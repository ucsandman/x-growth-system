# hype-audit-noetra-qwen3-eight-areas draft (audit 2026-12-23, verdict overstated)

Post 1
The claim going around is that Japan's Noetra outperformed Alibaba's Qwen3 across eight areas. I audited it. Verdict: overstated. Noetra led on the blended average of its own eight benchmarks, 0.63 and 0.61 against Qwen3 at 0.59. That is not a win in all eight.

Post 2
What actually shipped is still real. Two models on December 18, three months ahead of target: Noetra-110B, pretrained from scratch on 14 trillion tokens, and Noetra-226B-A20B, a mixture-of-experts model with about 20 billion active parameters. Both text-only for now.

Post 3
The Japanese strengths check out in Noetra's own charts. The 110B was highest of the compared models on JFBench, Japanese instruction following, at 0.41, and on the Japanese Safety Boundary Test at 0.88. If you want a domestic model for Japanese work, that part matters.

Post 4
But head to head against Qwen3-235B-A22B-Thinking-2507, the 226B was higher on five benchmarks, level on one, and lower on two. The 110B was higher on five and lower on three. On GPQA Diamond it was not close: 0.59 and 0.63 against Qwen3 at 0.81.

Post 5
The comparator is also doing a lot of work. Qwen3 here is last year's model, and in Noetra's own chart gemma-4-31B-it scored 0.64 overall, above both Noetra models, with every GLM-5.3 and Kimi-K3 setting higher at 0.65 to 0.75. Every number is Noetra's own evaluation of release candidates measured October 30, with access limited to screened organizations in Japan, so outsiders cannot rerun it yet. Most of the inflation happened in English coverage anyway. Noetra's own release claimed excellent performance against an unnamed existing open model, which its chart largely supports.

https://github.com/ucsandman/hype-audit/blob/main/audits/2026-12-23-noetra-outperformed-qwen3-eight-areas.md
