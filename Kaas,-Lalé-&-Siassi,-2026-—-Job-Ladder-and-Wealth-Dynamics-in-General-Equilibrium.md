### Kaas, Lalé & Siassi, 2026 — Job Ladder and Wealth Dynamics in General Equilibrium
**Citation key:** `kaas2026jobladder`
**Read on:** 2026-08-26
**Status:** ✅ read closely

**One-line summary:**
Combines an OLG incomplete-markets economy with a random-search job ladder (Cahuc-Postel-Vinay-Robin sequential bargaining) to show that search effort, job acceptance, and savings jointly decline with wealth and age — and that cutting UI benefits or tax progressivity raises output but lowers welfare, with sharply different effects by wealth and age.

**What it does (mechanism/method):**
Households save in a risk-free asset, choose active/passive search on and off the job, and either accept or reject job offers based on a wealth-dependent reservation productivity. Wages are set by sequential bargaining (not Nash bargaining, not posted wages): whichever firm stands to lose the worker bids up to marginal product, and the worker captures fraction η of the resulting surplus. Firms post vacancies subject to free entry; capital and the interest rate are endogenous, closing a mutual-fund asset market. Calibrated to German PASS/SOEP data; solved as a stationary equilibrium via nested fixed points (θ, τ0, r).

**Relevance to this project:**
- [x] Confirms something already in the proposal
- [x] Suggests a change to the model
- [x] Suggests a change to the related-literature framing
- [ ] Just background / no action needed

**Notes / open questions:**
- My directed-search mechanism (wealth → submarket choice → better jobs) is cleaner than theirs: in their model wealth pulls two ways at once (pickier ↑ but search effort ↓), so the wealth-job link is a net, calibration-dependent result, not a structural guarantee. Worth noting in lit review that stripping their effort margin would make the result just as clean as mine — so the honest contrast is "random search needs the effort margin shut off to match directed search's cleanliness," not "random search can't do it."
- Their decomposition (Appendix B.3) shows a lot of the "age" gradient in search/transitions is actually a wealth effect in disguise, concentrated in the first age groups — supports my choice to drop OLG entirely.
- No on-the-job search in my current baseline is a real gap relative to their job-ladder machinery — a worker's sector is locked in at hire; flag explicitly as scope choice, not silently.
- Their job-loss event study (earnings/consumption by wealth quartile, post-displacement) is a direct template for tracing my trade-liberalization shock dynamically instead of just via steady-state comparative statics.
- Mutual-fund ownership (shared with E-S and my model) neutralizes any financial-channel inequality — worth stating explicitly as an isolating assumption.
- Their floating interest rate roughly doubles the aggregate effect of a UI cut via capital-market amplification (GE vs PE in Table VII) — my fixed-R SOE assumption forgoes this channel; worth flagging, not fixing.
- Random search + sequential bargaining is the standard pairing to avoid the Diamond paradox without wage posting/commitment — useful methodological contrast to cite.

**→ Feeds into:** [[Topic – Wealth, Job Search, and Trade proposal]]