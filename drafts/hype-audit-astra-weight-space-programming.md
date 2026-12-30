# hype-audit-astra-weight-space-programming draft

Post 1
An MIT CSAIL team said GPT-6 Astra edited 0.016% of a model's weights and took its MATH-500 score from 7.9% to 48.1%. I audited the claim. Verdict: overstated. The number is real. The story around it is not what went viral.

Post 2
What checks out: the edited checkpoint was rerun independently and scored 51.0% on a full MATH-500 rerun. GSM8K went 13.8% to 67.1%, IFEval 21.0% to 62.3%. The authors published their logs and the edited model.

Post 3
The catch: the gain came from removing a reasoning loop, not adding math ability. The model was burning its full output limit on 93% of answers. After the edit that fell to 33.1%. The authors say so themselves. Fixing a loop lets a model finish answers it could already work out.

Post 4
And "just by looking at the raw weights" is not what the Qwen experiment did. It used a Python kernel, practice problems, up to 50 forward passes, and 80 Python executions over 20.3 hours. Raw weight reading was shown only on tiny networks of 17,253 weights. Qwen's 0.8 billion weights did not fit in context.

Post 5
The Gemma control confirms it. No loop to remove, MATH-500 moved 6.8% to at most 7.7%. Something real sits underneath, but the unified claim runs well ahead of it.

https://github.com/ucsandman/hype-audit/blob/main/audits/2026-11-04-astra-weight-space-programming.md
