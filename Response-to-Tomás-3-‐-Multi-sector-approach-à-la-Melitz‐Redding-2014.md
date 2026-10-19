*Draft, 15 Oct 2026. Covers Tomás's suggestion to add the multi-sector framework and study reallocation within and between sectors. Part of the [[Work in progress|Research-Proposal#work-in-progress]] section of the [[Research Proposal|Research-Proposal]].*

> "Talvez seja possível incluir aquele framework de multi-setores em cima do que você já tem. Neste caso, daria para estudar reallocation within e between sector."

**Short answer.** A within/between breakdown would be genuinely interesting: it would tell whether UI's productivity gain comes only from selection within sectors or also from reallocating labor toward comparative-advantage sectors, a channel specific to the open economy. But between-sector reallocation in Melitz-Redding rests on a technological complementarity that E-S do not have. Imported as is, the framework would either replicate the one-sector model or be driven by asymmetries I would have to assume. A version that starts from a sector-specific foreign demand shifter and then grounds it in a sector-specific productivity looks more promising; I leave the choice of framework open for now.

## 1. Why would a within/between breakdown be interesting?

*It would split UI's productivity gain into selection within sectors and reallocation across them.*

Let $\ell_s$ be sector $s$'s share of employment and $\Phi_s$ its average output per filled job. Aggregate productivity $\Phi = \sum_s \ell_s \Phi_s$ changes between two benefit levels as

$$\Delta \Phi = \underbrace{\sum_s \bar{\ell}_s\, \Delta \Phi_s}_{\text{within}} + \underbrace{\sum_s \Delta \ell_s\, \bar{\Phi}_s}_{\text{between}},$$

with bars denoting averages across the two levels. The within term is the mechanism of my one-sector model, applied sector by sector: UI redirects search toward productive firms and moves the survival and export thresholds. The between term would ask a new question: does UI also move labor toward the sectors where the economy has a comparative advantage? If it does so only in the open economy, it is a trade-specific source of the dual gain, distinct from the export threshold.

## 2. What drives between-sector reallocation in Melitz-Redding?

*A technological complementarity between countries' factor endowments and sectors' factor intensities.*

Following Bernard, Redding & Schott (2007) and Melitz & Redding (2014), preferences nest a Melitz CES aggregator within each sector in a Cobb-Douglas aggregator across sectors:

$$U = \prod_{s=1}^{S} C_s^{\beta_s}, \qquad C_s = \left(\int_{\omega \in \Omega_s} q(\omega)^{\rho}\, d\omega\right)^{1/\rho}, \qquad \rho = \frac{\sigma-1}{\sigma}.$$

The CES layer governs reallocation within sectors, through selection; the Cobb-Douglas layer fixes spending shares, $P_s C_s = \beta_s E$. Firms in every sector and country draw productivity from the *same* distribution. What differs is technology across sectors (factor intensity, skilled vs. unskilled labor) and endowments across countries. Comparative advantage comes from the interaction of the two, a log-supermodularity of productivity in country and sector characteristics (Costinot 2009). Liberalization moves factors toward comparative-advantage sectors and changes relative factor prices, and firm selection amplifies the effect: productivity differences across sectors are an equilibrium outcome, not an assumption.

## 3. Why would Melitz-Redding add little here?

*In E-S, the complementarity is in preferences, not in technology, so sectors would differ only by assumption.*

In E-S, a job produces the same output whoever fills it: worker wealth does not enter production. Sorting comes from a complementarity in preferences (wealthier workers are more willing to trade a lower job-finding rate for a higher wage), not from technology. Wealth is not a factor of production, so it cannot play the role of endowments in Heckscher-Ohlin. The same holds for wages. In Heckscher-Ohlin, wages differ because workers supply different inputs, and between-sector reallocation works by changing their relative prices. In E-S, all workers supply the same input: the surplus of a match is larger at productive firms because of the firm's productivity, and a worker's wage premium is the compensation for a lower job-finding probability, which wealthier workers can better afford to accept. There is no factor price for between-sector reallocation to move. Adding skill heterogeneity would restore that role, but it would add a second worker dimension on top of wealth and remove the tractability the model relies on.

Without it, sectors would be identical ex ante, as in Bernard, Redding & Schott. A filled job at a firm with productivity $\varphi$ in sector $s$ earns domestic revenue $r_s(\varphi) = A_s\varphi^{\rho}$, where the demand shifter satisfies

$$A_s \int \varphi^{\rho}\, dN_s(\varphi) = \beta_s E,$$

with $N_s$ the measure of filled jobs in $s$. Workers rank jobs by value, whatever the sector, so sectors matter only through $A_s$. Then:

- **Closed economy.** Sectors that differ only in their spending share $\beta_s$ behave alike up to scale: the multi-sector model replicates the one-sector model, and the between term is zero.
- **Open economy.** Sectors differ only through the foreign demand shifter $A^*_s$, which enters an exporter's revenue as $(A_s^{\sigma} + A_s^{*\sigma})^{1/\sigma}\varphi^{\rho} - f_x$. The sector label becomes one more source of heterogeneity in the value of exporting, and the between term is driven by an exogenous shifter rather than by a mechanism. This is a workable first step (Section 4), but a reduced-form one.

## 4. What framework could work?

*Open for now; a sector-specific foreign demand shifter is the natural first step, and a sector-specific productivity would give it structure.*

**First step: a sector-specific foreign demand shifter.** The simplest departure keeps sectors identical in technology and lets them differ only in foreign demand $A^*_s$, which a small open economy takes as given. In the closed economy, the model then collapses to the one-sector case, so any between-sector reallocation in the open economy is due to trade by construction, a clean benchmark for the decomposition. Export revenue, $(A_s^{\sigma} + A_s^{*\sigma})^{1/\sigma}\varphi^{\rho} - f_x$, is higher in high-$A^*_s$ sectors, so their exporting jobs are worth more, and UI, by letting poorer workers wait for them, could move labor toward those sectors. The shifter is reduced form: it summarizes foreign prices, foreign spending and comparative advantage without modeling them, but it can be calibrated to sectoral export shares.

**Second step: sector-specific productivity.** As in Kaas & Kircher (2015), where output multiplies an idiosyncratic and an aggregate productivity, a job in sector $s$ could produce $z_s\varphi$: $\varphi$ drawn from a common distribution, $z_s$ a sector-wide productivity. This is Ricardian comparative advantage, and it leaves the worker side untouched. Its implications are sharp:

- **Closed economy: $z_s$ is neutralized.** Revenue becomes $A_s z_s^{\rho}\varphi^{\rho}$, and the spending condition gives $A_s z_s^{\rho} = \beta_s E / \int \varphi^{\rho}\, dN_s$. Sector productivity drops out of job values: with unit elasticity across sectors, prices fall one for one with productivity.
- **Open economy: $z_s$ matters.** Export revenue, $(A_s^{\sigma} + A_s^{*\sigma})^{1/\sigma} z_s^{\rho}\varphi^{\rho} - f_x$, depends on $z_s$ through a foreign shifter the small open economy takes as given. Jobs in high-$z_s$ sectors are worth more, and UI, by letting poorer workers wait for them, could move labor toward those sectors.

Formally, $z_s$ works like the foreign shifter: since $A_s z_s^{\rho}$ is pinned by domestic spending, $z_s$ raises export revenue as a shifter $A^*_s z_s^{\rho}$ would. The second step thus gives the first a structural interpretation. Trade would then give sector productivity differences value, and the between term would measure how much UI helps realize them. Unlike $A^*_s$, $z_s$ is structural and can be disciplined with sectoral productivity data.

**Other avenues.** Sectors could differ in productivity dispersion, so that the within-sector gains from sorting differ across them; or in labor-market risk (separation or matching rates), which would interact with wealth through preferences, the same complementarity that drives sorting in E-S, much as factor intensity interacts with endowments in Heckscher-Ohlin.

**Implementation.** With directed search and no sector-specific skills, sectors enter only through revenue per job, so the extension adds one aggregate per sector outside E-S's solution loop. The sorting proof must then be redone with revenue in place of output, a check already pending for the one-sector model.

**Warning: the costs of switching sectors cannot be overlooked.** My model compares steady states and lets workers search in any sector at no cost. In practice, moving between sectors is costly: for Brazil, Dix-Carneiro (2014) estimates median switching costs of 1.4 to 2.7 times the average annual wage. As a result, the labor market responds strongly to trade liberalization, but the adjustment can take several years, and the delay substantially reduces the aggregate welfare gains. Comparing steady states therefore overstates the welfare gains of a policy change, since it ignores the cost of getting there, and a policy assessment must account for the transition. Because poor workers are the least able to finance these costs, UI could also help during the transition, which I leave for future work.

### References

- Bernard, A., Redding, S. & Schott, P. (2007). "Comparative Advantage and Heterogeneous Firms." *Review of Economic Studies*, 74(1).
- Costinot, A. (2009). "An Elementary Theory of Comparative Advantage." *Econometrica*, 77(4).
- Dix-Carneiro, R. (2014). "Trade Liberalization and Labor Market Dynamics." *Econometrica*, 82(3).
- Eeckhout, J. & Sepahsalari, A. (2024). "The Effect of Wealth on Worker Productivity." *Review of Economic Studies*, 91(3).
- Kaas, L. & Kircher, P. (2015). "Efficient Firm Dynamics in a Frictional Labor Market." *American Economic Review*, 105(10).
- Melitz, M. (2003). "The Impact of Trade on Intra-Industry Reallocations and Aggregate Industry Productivity." *Econometrica*, 71(6).
- Melitz, M. & Redding, S. (2014). "Heterogeneous Firms and Trade." In *Handbook of International Economics*, Vol. 4. Elsevier.
