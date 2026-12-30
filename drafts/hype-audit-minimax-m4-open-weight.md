# hype-audit-minimax-m4-open-weight draft (audit 2026-12-09, verdict overstated)

Post 1
MiniMax calls M4 an open-weight model. I audited the claim. Verdict: overstated. As of December 9, six days after the December 3 launch, there were no weights to download.

Post 2
What checks out: M4 is a real, live model, available through MiniMax's API at $0.80 per million input tokens and $3.10 per million output. Artificial Analysis scored it 47 on its Intelligence Index, tied with Kimi K3.1 Pro, at $1.74 per index task against Kimi's $3.68. The technical report is public and detailed: 78 pages, including an RL strategy across 28 domain experts.

Post 3
The catch is the label. Six days after launch the GitHub repo held only docs, figures, and the README. No weights, no license file, no release date. MiniMax's Hugging Face page had no M4 model as of December 5, and Artificial Analysis, the one independent evaluator to have run it, labels it proprietary.

Post 4
The fair reading is that open-weight is the intended distribution, not the current one. MiniMax says it will release the weights soon, after safety evaluations it puts at within the next few weeks, and its earlier flagship M3 is downloadable from Hugging Face. But the supporting numbers are still self-reported: top of the open field on 27 of 30 benchmarks comes from MiniMax's own report, with no independent rerun as of December 5.

Post 5
The honest label today is open-weight soon. The same week, Molmo 3 shipped downloadable weights and Prelude 9B shipped weights, data, code, and training logs. M4 shipped a paper, an API, and a promise. If the weights land within weeks, this ages into a footnote. Until then, the gap between soon and now is the whole audit.

https://github.com/ucsandman/hype-audit/blob/main/audits/2026-12-09-minimax-m4-open-weight.md
