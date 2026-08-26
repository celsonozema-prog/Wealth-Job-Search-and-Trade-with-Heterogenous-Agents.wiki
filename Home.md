# Wealth, Job Search, and Trade — Project Wiki

## Pages

| Page | Purpose |
|---|---|
| [[Proposal]] | Current full draft of the proposal (single page, kept up to date as the "live" version) |
| [[Literature Log]] | One entry per paper reviewed — citation, summary, relevance to the project. Append-only, chronological. |
| [[Topic – Directed Search & Wealth Sorting]] | Synthesis: worker-side literature (block recursivity, precautionary search, wealth-wage sorting) |
| [[Topic – Trade & the Export Margin]] | Synthesis: firm-side literature (Melitz-style selection, exporter wage premia) |
| [[Topic – SOE-HANK & Macro Environment]] | Synthesis: goods-market clearing, small-open-economy modeling choices, CES extension |
| [[Topic – Calibration & Computation]] | Synthesis: calibration targets, algorithm, computational feasibility |
| [[Key Insights]] | Short, living summary of the conclusions currently driving the model — read this first to get oriented |
| [[To-Do]] | Checklist of open tasks, organized by proposal section |

# Wealth, Job Search, and Trade

**Project Proposal**

by **Celso Nozema**
Universidade de Brasília (UnB)

> This proposal builds on Eeckhout & Sepahsalari (2024) *[eeckhout2024]* to construct a directed-search model of an open economy in which workers' wealth determines their access to a country's best jobs. Because the most productive firms are also the ones that export and pay the highest wages, wealthier workers self-select into the exporting sector — generating a joint distribution of wealth and sectoral employment endogenously, as an equilibrium outcome of precautionary search under uninsurable risk, rather than as an assumption imposed from the outset.

*Prepared as a project proposal for the Advanced Macroeconomics course, Insper, taught by Professor Tomás Martinez.*

---

## Table of Contents
- [Motivation](#motivation)
- [Related Literature](#related-literature)
  - [Wealth as Self-Insurance and Its Connection to Job Search Decisions](#wealth-as-self-insurance-and-its-connection-to-job-search-decisions)
  - [Wage Dispersion in Open-Economy Macroeconomics](#wage-dispersion-in-open-economy-macroeconomics)
- [The Model](#the-model)
- [Discussion](#discussion)
  - [Results and Comparative Statics](#results-and-comparative-statics)
- [Literature Log](#literature-log)
  - [Kaas, Lalé & Siassi, 2026 — Job Ladder and Wealth Dynamics in General Equilibrium](Kaas,-Lalé-&-Siassi,-2026-—-Job-Ladder-and-Wealth-Dynamics-in-General-Equilibrium)
- [Appendix](#appendix)
  - [Revisiting E–S Propositions](#revisiting-es-propositions)
  - [Embedding a Dixit–Stiglitz/CES Production Structure](#embedding-a-dixitstiglitzces-production-structure)
  - [Relation to the SOE-HANK Literature](#relation-to-the-soe-hank-literature)
  - [Emergent Concepts: The Real Exchange Rate and the Trade Balance](#emergent-concepts-the-real-exchange-rate-and-the-trade-balance)
  - [Computational Algorithm](#computational-algorithm)
  - [Calibration](#calibration)
- [References](#references)

---

## Motivation

The interaction between uninsurable idiosyncratic risk and consumption-saving decisions has been a staple of the heterogeneous-agent general equilibrium literature. Work decisions under uncertainty, by contrast, are typically treated in a simplified way, largely for reasons of tractability and bias inherited from an earlier generation of representative-agent models, where the aggregation of individual discrete choices had little bearing on outcomes.

This interaction between saving and work decisions, however, can't be overlooked: under incomplete asset markets, labor income risk doesn't only shape consumption and wealth passively — it also feeds back into the very search decisions that generate that income in the first place. As an unemployed worker's savings erode and she approaches a binding borrowing constraint, her ability to smooth consumption is compromised, making her willing to trade off wages for a higher probability of finding a job. Once savings are allowed to feed back into the job search margin itself, a wealth-driven sorting mechanism arises, highlighting wealth as a source of wage dispersion in its own right.

This dynamic is even more relevant in open-economy settings. Since exporting firms are more productive and have higher revenues, they are more willing to screen workers and can hence pay higher wages. Wage dispersion emerges naturally from access to foreign trade, sharpening the need to model discrete work decisions with greater accuracy.

## Related Literature

### Wealth as Self-Insurance and Its Connection to Job Search Decisions

Most heterogeneous-household general equilibrium models rely on random search, but recent work connecting consumption-saving decisions to discrete work choices relies instead on directed search — only there can a worker's wealth shape the wage-versus-matching-probability trade-off, rather than just how income is spent once received.

A key breakthrough enabling this shift was made by Menzio & Shi (2011) *[menzio2011]*, who showed that directed search models with on-the-job search admit a **block recursive** equilibrium, dramatically reducing the computational burden of embedding directed search.

Chaumont & Shi (2022) *[chaumont2022]* harness Menzio & Shi's block-recursive machinery to show that wealth and earnings reinforce each other in equilibrium: wealthier workers hold out for better-paying, harder-to-fill submarkets, and the resulting earnings further build their assets.

Herkenhoff et al. (2023) *[herkenhoff2023]* provide direct empirical support for this wealth-search channel, showing that access to credit lets displaced workers search longer and land jobs at more productive firms.

The main contribution of Alves (2022) *[alves2022]* is embedding a job ladder into a full HANK model. Search here is random rather than directed: it is search effort, not wealth, that governs meeting rates, with wealth serving only to smooth consumption. Even so, the paper charts a path for incorporating richer labor market dynamics into heterogeneous-agent general equilibrium models more broadly.

Finally, Eeckhout & Sepahsalari (2024) *[eeckhout2024]* provide the cornerstone for our project. Unlike the papers above, theirs is a model of heterogeneous *firms* as well as heterogeneous workers: firm productivity is not just a source of aggregate output, but a genuine state variable workers sort across. Risk-averse workers choose which wage-posting submarket to search in, trading off a higher wage against a lower matching probability; because search is risky, this choice depends on wealth — wealthier workers can absorb continued search and target better jobs, while poorer workers are pushed toward safer, lower-paying ones as a precautionary response. The result is a robust positive wealth-wage relationship driven purely by self-insurance, not productivity. This mechanism — wealth-driven sorting into jobs as an equilibrium outcome of labor market risk — is what our project builds on, extending it to incorporate the sectoral and trade-exposure heterogeneity motivating this proposal.

### Wage Dispersion in Open-Economy Macroeconomics

Wage dispersion in standard open-economy macroeconomics is typically absent, or else built on very stylized assumptions. In Uribe & Schmitt-Grohé (2017)'s *[uribe2017]* canonical framework, sectoral wage differences arise not from any frictional process, but from assuming that hours worked in each sector enter the utility function of an otherwise identical representative household separately — an assumption that is analytically convenient but not a realistic account of how workers actually sort, or fail to sort, across sectors.

The more recent SOE-HANK literature also deemphasizes wage dispersion. Druedahl et al. (2024) *[druedahl2024]* assign households permanently to a sector at the outset, while Auclert et al. (2021) *[auclert2021soe]* opt for a single competitive labor market. Guo et al. (2023) *[guo2023]* come closest to a genuine treatment, allowing households to differ in trade integration, but even there sectoral transition is simply governed by adjustment costs.

The trade literature offers a genuine, non-preference-based alternative. Melitz (2003) *[melitz2003]* shows only the most productive firms find it profitable to export, with a direct wage counterpart since more productive firms also pay higher wages. Helpman et al. (2010) *[helpman2010]* extend this to the worker side, embedding ability (not wealth) heterogeneity alongside firm heterogeneity: more productive firms match with higher-ability workers, and wage inequality emerges from this assortative matching.

This is the gap our project proposes to fill. If exporting firms are systematically higher-paying, access to an exporting-firm job is exactly the kind of harder-to-secure opportunity that, per Eeckhout & Sepahsalari (2024) and the empirical evidence in Herkenhoff et al. (2023), wealthier workers are better positioned to hold out and search for.

## The Model

Our model draws extensively from Eeckhout & Sepahsalari (2024) and borrows ingredients from Melitz (2003) and the small open economy macroeconomics literature (Uribe & Schmitt-Grohé, 2017). The objective is to extend E–S's precautionary job search motive to an open-economy environment in which the asset-holdings/job-productivity circular reinforcement dynamic finds a natural economic motive to emerge: since exporting firms are the most productive (Melitz, 2003) and can pay higher wages, wealthier, more patient job seekers are better positioned to hold out and search for a position in that sector. This is not a competing theory to the skill-based sorting mechanism of Helpman et al. (2010) — where wage inequality arises from assortative matching between firm productivity and *ex-ante worker ability* — but a complementary channel operating through *what a worker can afford*, rather than *who a worker is*. Chaumont & Shi (2022) show that on-the-job search further amplifies positive wealth-productivity sorting; we show the E–S framework already yields relevant results in this direction even before that extension, once a genuine export margin is introduced.

From E–S, we borrow entirely the directed search mechanism that gives rise to the positive assortative matching between savings and productivity/wages. We add trade to the model in similar fashion as Melitz (2003), by which iceberg costs and a sunk entry cost in international trade result in a productivity cutoff for firms to export. Lastly, external demand is fully elastic while domestic demand is downward sloping, a common feature of small open economy models such as Uribe & Schmitt-Grohé (2017).

### Time Horizon

- Discrete time, infinite horizon, $t = 0, 1, 2, \dots$
- A unit measure of infinitely-lived, ex-ante identical, risk-averse workers populate the economy.
- Agents discount the future at rate $\beta \in (0,1)$; a separate, exogenous gross return $R$ prices the risk-free savings instrument (small open economy assumption — the economy is a price-taker in the world capital market).

### Agents

- **Workers.** Measure one of workers, indexed by:
  - asset holdings $a_t \geq 0$ (no-borrowing constraint) if unemployed;
  - asset holdings $a_t$ and a wage $w_t$ if employed;
  - each worker supplies labor inelastically and can direct search toward at most one submarket per period.
- **Firms.** A continuum of potential firms, heterogeneous in productivity $y$, drawn from an exogenous distribution $H(y)$. Each firm operates **one job** (one vacancy, one match) — no internal margin of scale. The total measure of firms $H(y)$ is assumed large. Not all firms enter the market, not all firms export, nor are all firms searching for workers. The measure of firms that post vacancies is endogenous and denoted by $G(y)$ (with positive derivative $g(y)$).
- **Profits and Dividends.** Firm profits are pooled via a mutual-fund assumption and redistributed lump-sum to all workers as a dividend $d$, exactly as in the baseline model.

### Preferences and Technology

- Workers have time-separable CRRA utility over consumption:

$$
\mathbb{E}_0 \sum_{t=0}^\infty \beta^t \, u(c_t), \qquad u(c) = \frac{c^{1-\gamma}}{1-\gamma}
$$

- A matched job of type $y$ produces flow output $y$ (linear technology, one worker per job — as in the baseline).
- Firms and workers meet via **directed/competitive search**: a continuum of submarkets indexed by $(y,w)$, with market tightness $\theta(y,w)$ governing contact rates through a constant-returns matching function.
- Agents discount utility with factor $\beta < 1$. Savings can be invested in a dollar-denominated risk-free bond at a fixed rate $R = 1+r > 1$.
- Firms are owned by entrepreneurs who are risk neutral and who do not participate in the labor market. They have one job and can post a vacancy at cost $k$.
- Output produced at a firm of type $y$ is equal to $y$, which can either be sold domestically at price $p_d$ or abroad at $p_x = 1$ (one dollar), in which case trade costs will be incurred.

### Unemployment Benefit

- Unemployed workers receive a flow benefit $b$, financed by a proportional labor tax $\tau$ on employed workers' wages, following E–S:

$$
u\, b = \tau \int w \, dF_e(w)
$$

- Government budget is balanced period-by-period.

### Search Technology

Job search is **directed**: firms post a wage $w$, and the degree of competition for jobs governs the resulting frictions. The resulting market tightness $\theta \in [0,\infty]$ determines the probability that an unemployed worker finds a match, $m(\theta): [0,\infty] \to [0,1]$, and the probability that a firm fills its vacancy, $q(\theta): [0,\infty] \to [0,1]$. The two probabilities are linked by $q(\theta) = m(\theta)/\theta$. As is conventional, the matching function $m$ is assumed twice continuously differentiable, strictly concave, and with strictly decreasing elasticity; it also embeds constant returns to scale.

As is inherent to directed search, there is a separate submarket for each firm–worker type pair: heterogeneous firms and workers sort into distinct markets, while identical agents share a common one. Workers direct their search toward whichever firms offer the best combination of matching probability and wage, and firms can shape who applies to them by adjusting the terms of their wage offer. An unemployed worker searches until she finds a match; once employed, she holds the job until it is exogenously separated at rate $\lambda$.

### The Homogeneous Good Demand

This is the central structural change relative to the baseline, and it alters the character of goods-market equilibrium throughout the model.

**In E–S, there is no good price to solve for.** The baseline is a single-good, single-price economy: output is defined directly equal to $y$, and that same unit is chosen as the numeraire. Every worker's flow budget constraint is denominated in that one good, so whatever is produced is, by construction, absorbed into consumption and savings. Goods-market "clearing" in E–S is trivial.

**Our extension introduces a foreign demand, and relative prices justified by the introduction of competing demand curves, one domestic and one external.** In line with small open economy models, the elastic demand is domestic, not foreign. It is domestic absorption that has a genuine capacity constraint each period, while the world market is, from this small economy's point of view, effectively infinite (although perfectly elastic):

- The **foreign price is exogenous and fully elastic**: $p_x = 1$, fixed, reflecting standard small-open-economy price-taking in the world market for tradables. The country can sell (or fail to sell) any quantity abroad without moving this price.
- **Exporting is not costless, even at a fixed world price.** While $p_x = 1$ is exogenous, actually accessing that price requires the firm to incur two additional costs:
  - the **iceberg cost** $\tau > 1$, which effectively discounts the price received per unit shipped to $1/\tau$ rather than the full $p_x = 1$ — a real resource cost of reaching the foreign market;
  - the **fixed export cost** $f_x$, paid only while actively exporting, which is what generates the productivity threshold $y_x^*$.

  So while the small open economy assumption fixes *what the world is willing to pay*, *how cheaply the firm can get its output there* is governed by $\tau$ and $f_x$, exactly as in the standard trade-cost literature.
- The **domestic price $p_d$ is the object that must clear the market**, precisely because domestic *consumption* occurs entirely in units of the domestic good — households never consume the export good directly. It is pinned down by the household's own marginal utility of consumption:

$$
p_{d,t} = \frac{u'(c_t)}{\lambda_t}
$$

  where $\lambda_t$ is the marginal value of wealth. This reuses machinery E–S already has (CRRA utility) rather than requiring any new preference structure, foreign demand system, or elasticity parameter to be introduced from outside the model. Workers' wages are denominated in dollars and the only saving instrument (that pays $R$) is also in dollars.

**New market-clearing condition.** Because $p_d$ now floats, the model requires a genuine domestic goods-market-clearing condition — entirely absent from the baseline, where no such condition was needed:

$$
C_t = Y_t - X_t
$$

with $p_d$ adjusting each period until domestic absorption equals output net of what is exported. This is a substantive addition to the equilibrium definition, not a relabeling of anything already present in E–S.

### Actions and Timing

Within each period, the following decisions and events unfold in sequence.

1. **Firm entry, export status, and vacancy posting.** A firm's productivity $y$ is known from the outset — there is no ex-post productivity draw, unlike in Melitz (2003). Because the export decision, $y \geq y_x^*$, depends only on this already-known $y$ and on equilibrium prices $(p_d, \tau, f_x)$, a firm's export status is pinned down simultaneously with $y$ itself, not chosen as a separate act after entry. The firm therefore enters knowing whether it will export, and this status is already embedded in its continuation value $J(y,w)$ when it decides whether to post a vacancy at flow cost $k$ and, if so, at which wage $w$ to post it.

2. **Worker consumption-savings decision.** Every worker enters the period with her current state — asset holdings $a_t$ alone if unemployed, or $(a_t, w_t)$ if employed — and chooses consumption $c_t$ and next-period assets $a_{t+1} \geq 0$ subject to the relevant budget constraint (see below), taking as given the current price $p_{d,t}$, the interest rate $R$, and, if employed, her wage $w_t$.

3. **(Unemployed) worker search decision.** An unemployed worker chooses which submarket $(y,w)$ to direct her search toward, trading off the wage a submarket offers against the matching probability $m(\theta(y,w))$ it implies. This choice depends on her asset holdings $a_t$: the wealthier the worker, the better she can absorb continued search, and the more she is willing to target high-wage, low-tightness (harder-to-match) submarkets — including, in particular, submarkets posted by exporting firms, whose export-driven boost to $J(y,w)$ allows them to post higher wages. This is the wealth-driven sorting margin at the core of the model.

4. **Matching.** Given the measure of workers searching each submarket and the measure of firms posting vacancies there, matches occur according to the matching probabilities $m(\theta(y,w))$ and $q(\theta(y,w))$. A successful match assigns the worker a wage $w$ at a firm of productivity $y$ (and known export status); she becomes employed starting next period.

5. **Production and payment.** Employed workers supply labor inelastically and produce flow output $y$, which the firm allocates between the domestic and export markets according to its (already-determined) export status. Wages $w_t$ are paid out of this output, with any residual firm profit distributed as dividends $d_t$ to all workers via the mutual fund.

6. **Separation.** At the end of the period, each existing employment match is hit by an exogenous separation shock with probability $\delta$, independently across matches. A worker whose match is destroyed re-enters unemployment at the start of the following period, restarting the search process in step 3.

### Value Functions and Equilibrium

Following E–S's notation, let $U(a)$ denote the value of unemployment, $E(a,w)$ the value of employment, $V(y)$ the value to a firm of posting a vacancy, and $J(y,w)$ the value of a filled job. Adapted to reflect the dollar-denominated budget constraint and the export margin, they are:

**Unemployed worker.** An unemployed worker with assets $a$ chooses savings $a'$ and, simultaneously, which submarket $(y',w')$ to search in:

$$
U(a) = \max_{a' \geq 0,\, y',\, w'} \Big\{ u(c_u) + \beta\big[m(\theta(y',w'))\, E(a',w') + (1-m(\theta(y',w')))\, U(a')\big] \Big\}
$$

$$
\text{s.t.} \quad p_d\, c_u + a' = R\, a + b + d
$$

**Employed worker.** An employed worker with assets $a$ and wage $w$ chooses only savings $a'$, facing exogenous separation at rate $\lambda$:

$$
E(a,w) = \max_{a' \geq 0} \Big\{ u(c_e) + \beta\big[\lambda\, U(a') + (1-\lambda)\, E(a',w)\big] \Big\}
$$

$$
\text{s.t.} \quad p_d\, c_e + a' = R\, a + (1-\tau)\, w + d
$$

**Incompleteness of the credit market.** All workers' savings are limited by a borrowing constraint, $\underline{a}$.

**Firm's vacancy-posting value.** A firm of type $y$ posting a vacancy at cost $k$ chooses the wage $w$ to post, anticipating the resulting tightness $\theta(y,w)$ and matching probability $q(\theta(y,w))$:

$$
V(y) = -k + \max_{w} \; \beta\Big[q(\theta(y,w))\, J(y,w) + (1-q(\theta(y,w)))\, V(y)\Big]
$$

**Firm's filled-job value.** A filled job at productivity $y$, paying wage $w$, can either sell exclusively at home or exclusively abroad (per the corner-solution result discussed below). Notice, however, that conditional on survival, a matched firm's choice between serving the domestic or export market is pinned down entirely by time-invariant objects. So while the match persists, the comparison $J^d(y,w)$ versus $J^e(y,w)$ can never flip sign over time — a firm that is exporting in one period will find it optimal to export in every subsequent period the match survives, and likewise for a firm selling domestically.

*Domestic-only value:*

$$
J^d(y,w) = y\cdot p_d \; - \; w \; + \; \beta\big[\lambda\, V(y) + (1-\lambda)\, J^d(y,w)\big]
$$

*Exporting-only value:*

$$
J^e(y,w) = \frac{y}{\tau} - f_x \; - \; w \; + \; \beta\big[\lambda\, V(y) + (1-\lambda)\, J^e(y,w)\big]
$$

*Realized value:*

$$
J(y,w) = \max\big\{J^d(y,w),\ J^e(y,w)\big\}
$$

**Free entry / equilibrium threshold.** As in E–S, free entry does *not* drive $V(y)$ to zero for every firm — only the marginal entrant is indifferent. The equilibrium entry threshold $y^*$ satisfies

$$
V(y^*) = 0, \qquad V(y) > 0 \ \text{ for all } y > y^*
$$

with firms below $y^*$ never finding it worthwhile to post a vacancy at all.

**Export threshold — only the marginal firm is indifferent.** Exactly as free entry does not drive $V(y)$ to zero for every active firm, the export margin does not make every exporting firm indifferent between the two regimes either. The equilibrium export threshold $y_x^*$ is defined by

$$
J^d(y_x^*,w) = J^e(y_x^*,w), \qquad J^e(y,w) > J^d(y,w) \ \text{ for all } y > y_x^*
$$

Since $p_d$ is constant in equilibrium, the switching condition $J^e(y,w) \geq J^d(y,w)$ collapses to

$$
y\left(\frac{1}{\tau} - p_d\right) \geq f_x
$$

so the threshold $y_x^* = f_x/(1/\tau - p_d)$ emerges from the marginal exporting firm's value indifference.

This delivers the two-cutoff structure of the model: $y^*$ separates inactive from active firms, and $y_x^*$ separates domestic-only from exporting firms among those already active.

**Market clearing.** An equilibrium additionally requires:

- **Asset market clearing:** consistent with the small open economy, $R$ is exogenous and set by international rates. The only restriction on aggregate assets is given by the individual borrowing constraint.
- **Submarket consistency:** for every $(y,w)$ with positive vacancy creation, the measure of workers directing search there and the measure of vacancies posted there are mutually consistent with $\theta(y,w)$, exactly as in E–S's measure-preserving condition.
- **Domestic goods market clearing (innovation):** $C_t = Y_t - X_t$, with $p_d$ adjusting each period to equate domestic absorption with output net of exports — absent from the E–S baseline entirely, as discussed above.

## Discussion

The elements laid out above establish the core mechanics of the model, but several substantive questions remain open and are left for later stages of the project rather than resolved here. Rather than leaving these open questions unstated, we lay out below the key open issues (and conjectures) related to the macroeconomic analysis of results, leaving more technical and methodological topics to the appendix.

### Results and Comparative Statics

Once the equilibrium is fully characterized, the natural next step is a set of steady-state comparative statics exercises. Trade-side, labor-market-side, and cross-cutting exercises hold similarity to the ones found in Melitz (2003) and in E–S.

**Trade-side**
- **Trade liberalization** ($\tau \downarrow$ or $f_x \downarrow$): We expect that a fall in $y_x^*$ would expand the mass of exporters. The novel question is whether this is accompanied by a *tightening* of the wealth-wage sorting pattern: as exporting jobs become more numerous, does the wealth premium required to access them rise or fall?
- **Shape of the productivity distribution** ($H(y)$): Would a fatter tail (more high-productivity mass) raise the number of active firms and lower the productivity cutoff as in Melitz.

**Labor-market-side**
- **Unemployment insurance** ($b$): in E–S, $b$ governs the strength of the precautionary search motive — a more generous safety net weakens the wealth-wage sorting result, since even low-wealth workers can afford to search for better jobs. We expect this to also compress the export-sector wealth premium introduced by our extension.
- **Vacancy posting cost** ($k$): affects aggregate tightness and the entry threshold $y^*$; worth checking how it interacts with $y_x^*$.
- **Risk aversion** ($\gamma$, under CRRA): higher risk aversion should weaken the wealth-driven sorting mechanism directly, as workers become less willing to trade a lower matching probability for a higher wage regardless of wealth.

**Cross-cutting exercises**
- **Trade liberalization holding UI fixed vs. jointly varied**: since both $\tau/f_x$ and $b$ separately affect the sorting pattern, a natural exercise is to ask whether a more generous safety net dampens the distributional consequences of trade opening — i.e., whether unemployment insurance acts as a substitute for wealth in granting access to the export sector.
- **Decomposing the exporter wage premium**: how much of the observed wage gap between exporting and domestic-only firms is attributable to the productivity threshold $y_x^*$ itself (a pure Melitz-style selection effect) versus the wealth-driven sorting of workers into those jobs (an E–S-style effect).

---

## Appendix

### Revisiting E–S Propositions

Because both the firm value function $J(y,w)$ and the market-clearing condition are altered, **every proposition in E–S that relies on either object must be re-derived and checked for validity** under the new framework, including:

- Existence and uniqueness of the equilibrium entry threshold $y^*$, and of the exporting threshold of our extension $y_x^*$;
  - In particular, this requires characterizing the region of the parameter space — over $\tau$, $f_x$, and the underlying productivity distribution $H(y)$ — for which $y_x^* > y^*$ holds, since it is only in this region that the model's central mechanism is active (a strict, self-selected subset of active firms exporting);
- Monotonicity of the equilibrium wage schedule $w(y)$ in firm productivity;
- The core positive wealth–wage sorting result (workers with higher $a$ direct search toward higher-$w$, lower-$\theta$ submarkets);
- Properties of $J(y,w)$ (monotonicity in $y$, $w$) underlying the free-entry equilibrium;
- Characterization of the stationary distribution of active/posting firms.

We focus this validation exercise on the **CRRA** utility case, with **log utility** ($\gamma = 1$) as the leading special case for tractability and closed-form comparison with the original paper.

### Embedding a Dixit–Stiglitz/CES Production Structure

**What the baseline formulation delivers:** The exporting-cost structure developed above already reproduces the central qualitative result of Melitz (2003): a strict, endogenous productivity cutoff $y_x^*$ separating exporters from non-exporters, directly analogous to Melitz's $\varphi_x^* = \tau(f_x/f)^{1/(\sigma-1)}\varphi^*$, delivering a two-cutoff structure ($y^*$ for entry, $y_x^*$ for exporting) in which exporters are a strict, self-selected, higher-wage subset of active firms.

**What the baseline formulation doesn't deliver:** What it does *not* replicate is Melitz's prediction that active exporters serve *both* markets simultaneously at an interior split; in our baseline, a firm above $y_x^*$ exports its entire output, a corner solution driven by both the domestic and export prices being flat from an individual firm's perspective.

**Adding a CES consumption aggregator on the domestic side only (a lighter-weight fix):** Rather than introducing a full two-market CES structure with an endogenous foreign price index, it is enough to keep the export price flat and identical for every firm — $p_x(y) = 1/\tau$, exactly as in the baseline — while replacing the single reduced-form domestic price $p_d$ with a genuine CES demand curve over domestically-sold varieties, representing household preferences over a consumption bundle:

$$
q_d(y) = \left(\frac{p_d(y)}{P_d}\right)^{-\sigma} C, \qquad P_d = \left[\int_{\text{active firms}} p_d(y)^{1-\sigma}\, dG(y)\right]^{\frac{1}{1-\sigma}}
$$

**No labor margin is being introduced:** labor remains strictly indivisible, one worker per job, exactly as in the baseline. A firm's output $y$ is fixed the instant a match forms.

**How much to export (the 'new' margin that emerges instead):** With $y$ fixed and no production margin to distort, the decision left for the (operating) firm is how to *allocate* that fixed quantity across two markets, since we no longer will have a corner solution. Because domestic marginal revenue now declines as more of $y$ is sold at home, while the export price $1/\tau$ never moves, the firm faces a genuine interior optimum — sell domestically up to the point where domestic marginal revenue equals $1/\tau$, and export the remainder.

**What this genuinely changes in the environment:** The household's marginal-utility condition from the baseline, $p_d = u'(c)/\lambda$, is replaced by the standard two-tier condition that the marginal utility of the *composite* bundle prices $P_d \cdot C$ in the usual way, with $P_d$ now itself an equilibrium object built from the distribution of active firms' domestic prices, rather than a single reduced-form scalar.

**General gains:** This formulation resolves the corner-solution limitation of the baseline, preserves the individual, firm-specific nature of the export decision, and avoids introducing any new foreign-side machinery. It would require re-deriving the firm's revenue function, the export threshold, and the domestic market-clearing condition under this two-tier structure — which may be nontrivial.

### Relation to the SOE-HANK Literature

The existing small open economy-HANK literature has, for the most part, left little role for wage dispersion as a channel through which trade and openness are transmitted to households. Druedahl et al. (2024) and Auclert et al. (2021) both fix sectoral labor allocation — permanently, in the former, and by omitting a sectoral labor margin altogether, in the latter — so wages cannot differ across workers for reasons connected to trade exposure or sectoral sorting in either model. Guo et al. (2023) go further, introducing genuine heterogeneity in wages linked to a worker's sectoral assignment and exposure to trade. In their model, costly sectoral transitions give rise to this wage dispersion. Wage dispersion is thus the byproduct of a device that keeps workers from freely reallocating, rather than the outcome of a worker's own choice to search for, or be sorted into, a better-paying sector.

Guo et al. (2023) justify their simplified transition process on the grounds that sectoral transitions are infrequent in the data. This argument, however, is weakened when the transition margin is itself affected by wealth, as we expect to show. Indeed, their own robustness exercise shows that when integration status is allowed to correlate with steady-state net wealth, the transmission of foreign shocks changes.

Our model's intended results would be a strong point in favor of better modeling the joint distribution of wealth and labor allocation, and how they interact in a SOE-HANK environment.

### Emergent Concepts: The Real Exchange Rate and the Trade Balance

Although the model was not built with international finance questions specifically in mind, two key objects from that literature naturally emerge from it — the real exchange rate and the trade balance. That opens a route to speaking to international finance questions, at least qualitatively. Classic international finance questions — e.g., how trade liberalization or UI generosity affects the real exchange rate, or how the model's export threshold interacts with external balance — are promising avenues for future work.

**The real exchange rate:** Because the export price is fixed at the numeraire, $p_x = 1$, while the domestic price $p_d$ is the endogenous object that clears the domestic goods market, the ratio between the two defines a real exchange rate: it prices the same underlying good differently at home and abroad, and it moves in response to the same forces — productivity, trade costs, demand conditions — that drive real exchange rates in standard open-economy models.

**The trade balance and net foreign assets:** Aggregating the household budget constraint across all workers, and using the domestic goods-market-clearing condition $C_t = Y_t - X_t$, the economy's asset accumulation equation collapses to

$$
A_{t+1} - A_t = (R-1)A_t + X_t
$$

which is exactly the standard open-economy current account identity: the change in the country's net foreign asset position equals interest income on existing net foreign assets, $(R-1)A_t$, plus the trade balance, here simply $X_t$ since the baseline has no explicit import good.

### Computational Algorithm

E–S note that their problem is *not* block recursive, since two-sided heterogeneity (firm productivity and worker assets) makes the equilibrium distributions themselves a state variable that value functions and policies depend on. Our extension inherits this same non-block-recursive structure, and adds one further equilibrium object — the domestic price $p_d$, burdening further an already computationally heavy algorithm. Because $p_d$ affects both the regime cutoff $y_x^*$ and the household's consumption-savings problem simultaneously, this new price cannot be solved for independently of the rest of the fixed point — it must be iterated jointly with the distributions and value functions already present in E–S's algorithm, rather than solved as a separate, sequential step. We adapt their fixed-point algorithm (detailed in their Appendix B) accordingly:

**Outer loop: guesses.** For a given level of benefits $b$, the algorithm begins by guessing:

1. the dividend $d$;
2. the tax rate $\tau$;
3. the distribution of workers' assets (both employed and unemployed) and of firms posting vacancies;
4. the values of employment and unemployment, $E(a,w)$ and $U(a)$;
5. the labor-market-clearing condition determining the entry threshold $y^*$ and its measure; and
6. **(new)** the domestic price $p_d$, required to evaluate the firm's regime choice between $J^d(y,w)$ and $J^e(y,w)$ and to close the goods market — an object with no counterpart in E–S, where output is always absorbed at a fixed price by construction.

**Inner loop: eight steps, adapted.**

1. **Regime assignment (new).** Given the current guess of $p_d$, compute the export threshold $y_x^* = f_x/(1/\tau - p_d)$ and partition firms into domestic-only ($y < y_x^*$) and exporting ($y \geq y_x^*$) regimes, so that each firm's relevant continuation value — $J^d(y,w)$ or $J^e(y,w)$ — is unambiguous before proceeding.
2. **Submarket sorting.** As in E–S, given the distribution of unemployed workers and vacancies, sort the top workers and firms into the first submarket and compute the job-finding rate and wage there; then move to the next submarket using the first-order condition of the allocation problem with respect to productivity, again computing the job-finding rate and wage — now using the regime-appropriate value function $J^d$ or $J^e$ from step 1.
3. **Market-clearing check on submarkets.** Continue across submarkets until reaching the boundary of at least one distribution, and verify labor-market clearing; if it fails, adjust the entry cutoff $y^*$ and repeat.
4. **Household problem.** Solve the consumer's dynamic non-linear programming problem for $\{c,a'\}$, taking $p_d$, $w$, $d$, $\tau$ as given.
5. **Distribution updating.** Check convergence of the distributions of firm types and worker assets (employed and unemployed), and update.
6. **Domestic goods-market clearing (new).** Using the updated household consumption policy and the firm output implied by the regime assignment in step 1, compute aggregate output $Y_t$, exports $X_t = \int_{y_x^*}^{\infty} y \, dG(y)$, and aggregate consumption $C_t$. Check whether $C_t = Y_t - X_t$ holds; if not, update the guess of $p_d$ and return to step 1. This step has no analogue in E–S, whose single-good, fixed-price economy clears the goods market by construction.
7. **Government budget check.** Verify that total tax revenue equals total benefits paid; if not, update $\tau$.
8. **Dividend check.** Verify the guessed dividend $d$ is consistent with aggregate firm profits; if not, update and return to step 1.

### Calibration

Following the same two-step logic as E–S (labor market/preference parameters) and Melitz (2003) (trade parameters), we propose the following calibration targets.

| Parameter | Description | Target / Source |
|---|---|---|
| $\beta$ | Discount factor | Annual real interest rate $\approx 2\%$ |
| $R$ | Exogenous world return on savings | Standard SOE calibration (E–S) |
| $\gamma$ | CRRA risk aversion | Standard value (e.g. 2), log case as benchmark |
| $b$ | UI replacement rate | Matches E–S / standard UI generosity ($\sim$50%) |
| $k$ | Vacancy posting cost | Share of average productivity (Shimer 2005, $\approx 21\%$) |
| $H(y)$ | Firm productivity distribution | Pareto shape, calibrated to residual wage / firm-size dispersion (Melitz-style) |
| $\tau$ | Iceberg trade cost | Standard trade-cost estimates (gravity literature) |
| $f_x$ | Fixed export cost | Matches share of exporting firms in the data |
| — | Export wage premium | Matches empirical exporter wage premium (e.g. Bernard–Jensen-type estimates) |
| — | Export share of output | Matches aggregate exports/GDP ratio |

*Table: Proposed calibration targets, combining E–S labor-market/preference parameters with Melitz-style trade parameters.*

---

## References

Alves, F. (2022). *Job Ladder and Business Cycles*. Bank of Canada Staff Working Paper No. 22-14.

Auclert, A., Rognlie, M., Souchier, M., & Straub, L. (2021). *Exchange Rates and Monetary Policy with Heterogeneous Agents: Sizing Up the Real Income Channel*. NBER Working Paper No. 28872.

Chaumont, G., & Shi, S. (2022). Wealth Accumulation, On-the-Job Search and Inequality. *Journal of Monetary Economics*, 128, 51–71.

Druedahl, J., & Ravn, S. H. (2024). *The Transmission of Foreign Demand Shocks*. Working paper.

Eeckhout, J., & Sepahsalari, A. (2023). The Effect of Wealth on Worker Productivity. *Review of Economic Studies*, 91(3), 1584–1633.

Guo, X., Ottonello, P., & Perez, D. J. (2023). Monetary Policy and Redistribution in Open Economies. *Journal of Political Economy Macroeconomics*, 1(1), 191–241.

Helpman, E., Itskhoki, O., & Redding, S. (2010). Inequality and Unemployment in a Global Economy. *Econometrica*, 78(4), 1239–1283.

Herkenhoff, K., Phillips, G. M., & Cohen-Cole, E. (2023). How Credit Constraints Impact Job Finding Rates, Sorting & Aggregate Output. *Review of Economic Studies*, rdad104.

Melitz, M. J. (2003). The Impact of Trade on Intra-Industry Reallocations and Aggregate Industry Productivity. *Econometrica*, 71(6), 1695–1725.

Menzio, G., & Shi, S. (2011). Efficient Search on the Job and the Business Cycle. *Journal of Political Economy*, 119(3), 468–510.

Uribe, M., & Schmitt-Grohé, S. (2017). *Open Economy Macroeconomics*. Princeton, NJ: Princeton University Press.

> *Note:* the text's in-text date for Eeckhout & Sepahsalari is given as 2024, while the `.bib` entry lists the *Review of Economic Studies* publication year as 2023 (likely the online/advance-access vs. print-issue year). Kept as 2024 in-text per the original proposal; flagging the discrepancy in case you want to standardize one or the other.


Workflow: read paper → log it → update the relevant topic page → if it changes your view, note it in Key Insights → check off / add to To-Do.
