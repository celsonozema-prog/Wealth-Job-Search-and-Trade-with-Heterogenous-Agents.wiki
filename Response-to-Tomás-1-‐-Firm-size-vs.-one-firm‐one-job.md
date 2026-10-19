*Draft, 12 Oct 2026. Covers Tomás's first comment and his pointer to Leo Kaas's paper on directed search with heterogeneous firms, taken to be Kaas & Kircher (2015). Part of the [[Work in progress|Research-Proposal#work-in-progress]] section of the [[Research Proposal|Research-Proposal]].*

> "O modelo de Melitz é um modelo em que as firmas têm tamanhos diferentes. Inclusive um dos resultados é a realocação do trabalho entre firmas de diferentes tamanhos após uma liberalização comercial. No seu caso, como eu pensaria sobre isso? [...] será que não vale a pena dar uma olhada no paper do Leo Kaas de direct search com firmas heterogêneas?"

**Short answer.** I keep the one firm–one job structure of Eeckhout & Sepahsalari (E-S). In both Melitz and Kaas & Kircher (K-K), firm size serves a specific mechanism. Under directed search, the mechanism size delivers in Melitz — turning productivity into value and reallocating labor toward productive firms — has a counterpart that does not require size.

## 1. Why do E-S use one firm–one job?

*It delivers positive assortative matching, which makes two-sided heterogeneity tractable.*

In E-S, one firm–one job does not buy block recursivity, as it does in Menzio & Shi (2010), but positive assortative matching (PAM) under a condition related to DARA (building on Legros & Newman 2007): it makes the allocation a one-to-one assignment of worker wealth to firm productivity. With multi-worker firms, a firm could hire across wealth levels and the assignment would no longer be one-to-one. PAM, in turn, makes sorting and market clearing tractable despite two-sided heterogeneity: the equilibrium is a monotone map from wealth to productivity, market clearing is written along it (E-S, eq. 6), and the model is solved submarket by submarket, anchored by free entry at the marginal firm.

## 2. Why does Melitz need firm size?

*Size is a function of productivity, so reallocation across firm sizes is reallocation across productivity types.*

With CES demand, size is a deterministic, increasing function of φ: it adds no dimension beyond productivity. Scale is how productivity becomes profit. It drives selection, reallocation, and the firm-level facts the model was built to match: exporters are few, larger, more productive and higher-paying (Bernard & Jensen 1995, 1999).

My model keeps selection and reallocation through a different channel: revenue per job still rises with productivity, and the fixed export cost is covered by the value of a filled job rather than by scale.

UI and the fixed export cost determine which productivity types are inactive, active only domestically, or exporting, and employment shifts across types accordingly. The model can target the exporter productivity and wage premia, the share of exporters and their employment share, but not the firm-level size premium. For a question about UI, output and productivity, the relevant object seems to be the employment share by productivity type, not the size of individual firms.

## 3. Why do Kaas & Kircher need firm size?

*Adding size would bring back Melitz-style reallocation, but size removes what makes E-S tractable, and wealth heterogeneity removes what makes K-K tractable.*

**Melitz and K-K.** I focus on K-K's stationary model, the version closest to mine: as in Melitz and in my model, firms keep their productivity for life and die at an exogenous rate. The difference lies in hiring. In Melitz, the labor market is frictionless, so size depends on productivity alone. In K-K, hiring is frictional and recruitment costs are convex, so firms grow gradually toward a target size. Since firms enter and die every period, the steady state features firms with the same productivity but different ages, and hence different sizes, side by side; at any given age, more productive firms are larger.

**What size could add to my model.** If more productive firms are larger, exporters concentrate more employment, so the exporter wage premium, and with it the scope for UI to broaden access to it, could reach more workers. Size would also give UI an intensive margin: as benefits redirect search toward productive firms, those firms could absorb more workers by growing, not only by crossing the survival and export thresholds. This is the reallocation across firms of different sizes that Tomás points to, driven here by UI rather than by liberalization.

**What size costs.** The central cost is tractability. Each model owes its tractability to something the other lacks:

- *E-S's tractability comes from one firm–one job.* With one job per firm, the allocation is a one-to-one assignment of wealth to productivity, which delivers PAM and lets sorting and market clearing be solved submarket by submarket (Section 1). With size, a firm hires many workers, possibly of different wealth, and this route closes.
- *K-K's tractability comes from a single value of search.* Since unemployed workers can apply to new entrants, a single entry condition pins down the value of search, and firms' decisions do not depend on the distribution of firms. K-K explicitly note that this survives in the risk-averse environment of Acemoglu & Shimer (1999), a model closely related to E-S and to mine, where uninsured workers crowd into low-productivity firms, the very misallocation UI corrects in E-S. It works there because A-S's baseline model assumes CARA preferences, under which wealth does not affect search: all workers face the same wage–tightness tradeoff, whatever their wealth. Under DARA, as in E-S, wealth changes that tradeoff, which is precisely what generates sorting, and this route closes.

A model with both size and wealth heterogeneity under DARA would therefore have neither. Size would also loosen the link between wealth and productivity that sorting relies on. With linear recruitment costs, firms expand until the marginal value of a hire equals the common cost of hiring, so the contracts they offer no longer depend on productivity (K-K: the job-filling rate "is independent of any firm or size characteristics"), removing the firm-side complementarity behind sorting: wealth would sort into wages rather than into productivity. With convex costs, contracts depend on productivity, size and age jointly.

**Size would also change how the surplus is split, and make UI's effects ambiguous.** In E-S, the job is indivisible, so the wage is a share of the whole surplus of the job, which scales with productivity. With size, a firm hires until the value of the marginal hire equals the cost of hiring and pays a wage tied to that marginal hire; under decreasing returns, the surplus from inframarginal hires accrues to the firm as profit. The larger the firm, the smaller the share of its productivity advantage that reaches workers as wages. UI's effects would then pull in opposite directions: the intensive margin could raise its output gain, but the flatter wage–productivity gradient weakens the redirection of search that drives that gain, and shrinks its wage gain. Which force dominates depends on the convexity of recruitment costs, a parameter with no counterpart in my model. With one firm–one job, the channel is sharp: UI redirects search toward productive firms, and productivity and wages move together. This is the positive assortative matching of wealth into productivity whose implications E-S validate empirically: wealthier workers take longer to find jobs and earn higher wages (Lise 2013; Card et al. 2007; Chetty 2008).

## 4. Why one firm–one job here?

*It is standard, keeps the focus on two-sided heterogeneity, and already has a counterpart to size.*

- **Tradition.** One firm–one job is the standard environment in directed search (Moen 1997; Acemoglu & Shimer 1999; Burdett, Shi & Wright 2001; Eeckhout & Kircher 2010), largely because it buys tractability. In Menzio & Shi (2010), entering a submarket means creating a job, and the value of a job depends only on the job itself, so free entry pins down tightness submarket by submarket.
- **Focus.** The contribution is the interaction between worker wealth and firm productivity. Keeping each side simple isolates it and keeps the sorting result interpretable.
- **A counterpart to size.** More productive firms post higher wages, attract longer queues and fill faster, so their submarkets keep a higher ratio of filled to vacant positions. That ratio plays the role of size, and queue length is the channel through which productivity becomes value. UI acts directly on it: higher benefits lengthen queues at productive firms and thin them at unproductive ones, which is what moves the survival and export thresholds.

### References

- Acemoglu, D. & Shimer, R. (1999). "Efficient Unemployment Insurance." *Journal of Political Economy*, 107(5).
- Bernard, A. & Jensen, J. B. (1995). "Exporters, Jobs, and Wages in U.S. Manufacturing: 1976–1987." *Brookings Papers on Economic Activity: Microeconomics*.
- Bernard, A. & Jensen, J. B. (1999). "Exceptional Exporter Performance: Cause, Effect, or Both?" *Journal of International Economics*, 47(1).
- Burdett, K., Shi, S. & Wright, R. (2001). "Pricing and Matching with Frictions." *Journal of Political Economy*, 109(5).
- Card, D., Chetty, R. & Weber, A. (2007). "Cash-on-Hand and Competing Models of Intertemporal Behavior: New Evidence from the Labor Market." *Quarterly Journal of Economics*, 122(4).
- Chetty, R. (2008). "Moral Hazard versus Liquidity and Optimal Unemployment Insurance." *Journal of Political Economy*, 116(2).
- Eeckhout, J. & Kircher, P. (2010). "Sorting and Decentralized Price Competition." *Econometrica*, 78(2).
- Eeckhout, J. & Sepahsalari, A. (2024). "The Effect of Wealth on Worker Productivity." *Review of Economic Studies*, 91(3).
- Kaas, L. & Kircher, P. (2015). "Efficient Firm Dynamics in a Frictional Labor Market." *American Economic Review*, 105(10).
- Legros, P. & Newman, A. (2007). "Beauty Is a Beast, Frog Is a Prince: Assortative Matching with Nontransferabilities." *Econometrica*, 75(4).
- Lise, J. (2013). "On-the-Job Search and Precautionary Savings." *Review of Economic Studies*, 80(3).
- Melitz, M. (2003). "The Impact of Trade on Intra-Industry Reallocations and Aggregate Industry Productivity." *Econometrica*, 71(6).
- Menzio, G. & Shi, S. (2010). "Block Recursive Equilibria for Stochastic Models of Search on the Job." *Journal of Economic Theory*, 145(4).
- Moen, E. (1997). "Competitive Search Equilibrium." *Journal of Political Economy*, 105(2).
