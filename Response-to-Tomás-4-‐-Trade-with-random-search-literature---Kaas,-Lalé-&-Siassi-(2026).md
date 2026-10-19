*Draft, 19 Oct 2026. Covers Tomás's pointer to Kaas, Lalé & Siassi (2026) and to the trade-with-search literature. Part of the [[Work in progress|Research-Proposal#work-in-progress]] section of the [[Research Proposal|Research-Proposal]].*

> "Tem vários papers de trade com (random) search (posso te mandar no futuro), e na última edição do Econometrica saiu um paper do Leo Kaas sobre wealth e job ladder (além do outro paper que eu mencionei acima). Acho que vale a pena você dar uma olhada nessa literatura."

**Short answer.** I would be glad to receive the trade-with-search papers. I intend to check whether the machinery I propose is really necessary, and that includes the choice between random and directed search. To do so, I will compare results as I switch, one at a time, between (i) an open and a closed economy, (ii) CES and linear aggregation, and (iii) random and directed search, under a common calibration (Section 5). Random search is therefore an interesting benchmark against which to compare my model. Before settling on directed search, I briefly looked at random-search formulations that deliver comparable results, with endogenous search effort (Lentz & Tranæs 2005) or on-the-job search (Lise 2013). Kaas, Lalé & Siassi (2026, KLS) show that random search can reproduce the facts my model relies on: wealthier workers search less and find jobs more slowly, and UI faces an output–productivity tradeoff. The link between wealth and job quality is instrumental to my question, so random search is a valid alternative. For now, I keep directed search because of how UI reaches firms: through queues, it redirects applicants toward productive firms, whereas under random search it raises the value of all surviving firms alike. KLS also show that search effort matters empirically; since effort works against my mechanism, my random-search benchmark abstracts from it, and I state what this costs.

## 1. What does KLS show about wealth and job quality?

*With random search, the link is not unequivocal; it becomes clean only once the effort margin is shut down.*

KLS build a random-search job ladder with sequential wage bargaining (Cahuc, Postel-Vinay & Robin 2006). Using German household data, they document that active search and job-finding rates decline with wealth, and their model reproduces these facts. In the model, wealth affects job mobility through two margins that pull in opposite directions: wealthier workers are more selective, turning down more offers, but they also search less intensively, which slows their climb up the ladder. The link between wealth and job quality is therefore the net of the two, and it becomes clean only if search intensity is fixed. For my question, this ambiguity is not a problem: the link is instrumental, and what matters is that random search reproduces the facts my model relies on.

## 2. What does the effort margin imply for my model?

*Effort works against my mechanism, so my random-search benchmark abstracts from it; this has a cost that must be made explicit.*

In KLS, UI lowers search effort and hence matching, an output cost on top of the congestion that drives E-S's tradeoff. The effort margin therefore works against the dual gain. Since my directed-search model abstracts from effort, as E-S do, the natural random-search benchmark is one without effort, so that the two search protocols are compared on equal terms. What this gives up: the decline of search effort with wealth documented by KLS, and the part of UI's employment response that runs through effort. Both versions therefore understate UI's output cost by the same channel, so the comparison between protocols is fair, but the size of any dual gain is overstated.

## 3. Is the output–productivity tradeoff structural?

*It is a quantitative result in both KLS and E-S, so any dual gain must be attributed under a common calibration.*

In both KLS and E-S, the output–productivity tradeoff is the outcome of a calibrated model, not a theorem. That it appears under two search protocols and different data suggests it is robust, not that it is structural. This contrasts with Acemoglu & Shimer (1999), who prove that some level of UI raises output when firms can adjust capital. The distinction matters for my question: a different calibration of E-S might itself deliver a dual gain, so the contribution of trade must be isolated rather than assumed (Section 5). KLS themselves list firm heterogeneity as a direction that might change the policy implications (conclusion, p. 1482).

## 4. Why directed search, and why keep random search open?

*Directed search redirects applicants toward productive firms; random search raises the value of all surviving firms alike.*

In KLS, firms are identical and productivity is match-specific, so there are no firm types for UI to act on; Chaumont & Shi (2022) use directed search, but with homogeneous firms, so wealth sorts into wages rather than productivity. With ex-ante heterogeneous firms, as in E-S and my model, both protocols let UI reach the firm side, but differently.

- **Random search without effort.** Wealth affects only which offers a worker accepts: reservation productivity rises with wealth, so the wealth–job quality link is clean. UI raises reservation productivity, most for poorer workers, so low-productivity firms are rejected more often and exit at the bottom. Remaining vacancies then meet applicants more often, which raises the value of all surviving firms, by more in levels at the top, where the surplus is larger; the export threshold can fall as well. Wages are bargained rather than posted.
- **Directed search.** A firm's value depends on the queue it attracts. By changing where the unemployed apply, UI thins queues at unproductive firms and lengthens them at productive ones, so the gain is concentrated where the export threshold is.

The difference is therefore one of targeting, not of existence. Directed search is the natural choice because it targets the export margin and keeps E-S's closed economy as a special case; random search remains a natural benchmark for how much of the dual gain depends on that targeting.

## 5. How can the dual gain be attributed?

*By comparing nested versions of the model, under a common calibration, along three dimensions.*

Three ingredients can each make job values respond to UI, and only one of them is trade:

- **Search protocol:** directed vs. random (without effort).
- **Trade:** closed vs. open economy.
- **Demand:** linear revenue, as in E-S, vs. CES. With CES, the exit of low-productivity firms raises the price index and the revenue of survivors even without trade, so CES alone might deliver a dual gain.

E-S is the vertex (directed, closed, linear). The main path is E-S → closed CES → open CES, with directed search; the random-search versions serve as robustness. Comparing these economies under the same parameters attributes any dual gain to each ingredient, rather than to the calibration. Before that, solving E-S's closed economy over a range of calibrations would show whether the dual gain already appears there, which determines whether trade creates the dual gain or widens the range where it exists. With CES, output must be measured with care, since fewer varieties also lower the consumption aggregator.

## 6. What comes next?

*The trade-with-search literature.*

I would be glad to receive the trade papers with (random) search you mentioned. The question I would bring to them is how, in each model, a policy that changes workers' search reaches the firm side: through queues, through selectivity, or through prices.

### References

- Acemoglu, D. & Shimer, R. (1999). "Efficient Unemployment Insurance." *Journal of Political Economy*, 107(5).
- Cahuc, P., Postel-Vinay, F. & Robin, J.-M. (2006). "Wage Bargaining with On-the-Job Search: Theory and Evidence." *Econometrica*, 74(2).
- Chaumont, G. & Shi, S. (2022). "Wealth Accumulation, On-the-Job Search and Inequality." *Journal of Monetary Economics*, 128.
- Eeckhout, J. & Sepahsalari, A. (2024). "The Effect of Wealth on Worker Productivity." *Review of Economic Studies*, 91(3).
- Kaas, L., Lalé, E. & Siassi, N. (2026). "Job Ladder and Wealth Dynamics in General Equilibrium." *Econometrica*, 94(4).
- Lentz, R. & Tranæs, T. (2005). "Job Search and Savings: Wealth Effects and Duration Dependence." *Journal of Labor Economics*, 23(3).
- Lise, J. (2013). "On-the-Job Search and Precautionary Savings." *Review of Economic Studies*, 80(3).
