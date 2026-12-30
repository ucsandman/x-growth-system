# hype-audit-gpt63-astra-one-tenth-cost draft (audit 2026-12-16, verdict mostly true)

Post 1
OpenAI says GPT-6.3 Astra beats Fable on Terminal-Bench 4.1 at one-tenth of Fable's cost per task. I audited the claim. Verdict: mostly true. Astra scored 67.3% at $4.40 per task against Fable 5.2 at 65.8% and $49.98.

Post 2
The ratio is not rounding. $4.40 against $49.98 is 0.088, and on the Terminal-Bench leaderboard's own Astra cost figure of $5.01 it is 0.100, exactly one-tenth. Gemini 4 Neon sat at 61.2% and $5.82 in the same table.

Post 3
It also holds off OpenAI's page. An independent re-read on December 14 found the headline true on all four scoreboards that carry the benchmark, with Astra's lead over Fable 5.2 ranging from 1.5 points in OpenAI's table to 5.5 on the Vals Index. Five of the nine table rows match public scoreboards on every score.

Post 4
The catch is what the number bundles. The three models ran in three different agent harnesses, and OpenAI's row ran at medium effort with no same-harness, same-effort Fable run published next to it. Score and cost here are model plus harness plus effort, not the model alone. Two of the nine rows could not be matched to any public scoreboard at all.

Post 5
So one-tenth the cost is a leaderboard fact, not a promise about your bill. Run Fable in a leaner harness or Astra at higher effort and the 10x gap should not be expected to transfer unchanged. Astra's own cost is already quoted two ways, $4.40 and $5.01.

https://github.com/ucsandman/hype-audit/blob/main/audits/2026-12-16-gpt63-astra-one-tenth-cost.md
