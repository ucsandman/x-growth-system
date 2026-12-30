# claim-notary draft (discovery-loop Claim Notary, shipped Nov 26)

Post 1
I checked 23 public circle-packing claims made by or about AI systems. 9 of them do not hold. I built a notary that re-checks any claim and hands back a receipt anyone can re-run.

Post 2
AI makes claims cheap now, and the people who keep the benchmarks spend their time checking them. The notary takes a claim and its coordinates and runs two verifiers that share no code: one in floats, one in exact integer arithmetic on the printed decimals. If they disagree, the verdict is insufficient_spec.

Post 3
8 of Hyra's 9 records fail. Their circles cross the square's edge by up to 7.7e-10 and overlap each other, 58,000 to 614,000 times what rounding their printed decimals can cause. Rasim Abiyev's N=104 fails too, by about 21 times its rounding allowance. The claims that hold include AlphaEvolve's N=26 and N=32, and Arnold Castro's N=84.

Post 4
Before checking anyone else, it checked our own paper first. The "2.4% to 5.4% over prior records" line held: all 10 rows of Table 2 check out against the files in Git. The planted-cheat gate catches 10 of 10 planted cheats and 5 of 5 tampered receipts, and goes red when both verifiers are broken.

Post 5
Every receipt is re-derived from its claim card on every push and every night at 07:17 UTC. A receipt whose outcome no longer reproduces fails the run. The point is not to catch people. It is that a claim with a receipt attached costs nothing to believe and nothing to check.

https://github.com/ucsandman/discovery-loop/blob/main/docs/NOTARY.md
