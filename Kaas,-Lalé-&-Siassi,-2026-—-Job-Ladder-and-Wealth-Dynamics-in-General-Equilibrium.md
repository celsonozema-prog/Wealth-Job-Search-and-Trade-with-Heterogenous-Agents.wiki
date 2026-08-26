# Notes: What I Can Take From Kaas et al. for My Proposal

## Same result, different mechanism
We both want the same result — wealthy workers end up in better jobs — but
get there differently. **I use directed search** (workers choose which job
market to apply to, trading wage against risk); **Kaas et al. use random
search** (workers meet jobs by chance, then decide whether to accept, and
how hard to search). That difference matters more than it first looks.

## My mechanism is cleaner — but I should say exactly why
In Kaas et al., wealth pulls two ways at once: rich workers are pickier
(good for job quality) but also search less (bad for it). **The wealth-job
link only survives because their calibration happens to make pickiness
win.** My directed-search setup doesn't have this problem — wealthier
workers simply choose better markets, full stop.

- **Framing for the lit section:** not "directed search is the only way to
  get this result," but "directed search delivers it as a clean structural
  result, while random search delivers it only as a byproduct of two
  competing forces that happen to net out the right way."
- **Caveat to keep in my back pocket:** strip the effort margin out of
  Kaas et al. (fixed search intensity, wealth only affecting which offers
  get accepted) and their wealth-job link becomes just as clean as mine —
  pickiness is the only channel left. So the honest claim isn't "random
  search can't deliver a clean result," it's "random search only delivers a
  clean result once you shut down the effort margin, and Kaas et al.'s own
  evidence says that margin is real and matters empirically." Stronger,
  more precise point — use this version.

## Gap in my baseline: no on-the-job search
My model has no on-the-job search — a worker's sector is locked in at the
moment of hire. Kaas et al.'s job-ladder machinery is built entirely around
workers climbing *after* they're hired, via later outside offers. Without
it, a worker who starts at a domestic firm can only reach the export sector
by going through unemployment again. **State this explicitly as a scope
choice, not a silent gap.**

## Free empirical support: age is really wealth in disguise
Kaas et al. show that a lot of what looks like an age effect in real data
is really a wealth effect wearing an age costume (wealth, not age itself,
drives reduced search/pickier behavior early in life). **Direct support for
skipping an OLG/life-cycle structure** — I'm not losing the main mechanism,
I'm isolating it.

## Template worth stealing: the job-loss event study
Kaas et al.'s job-loss event study — tracking earnings and consumption for
displaced workers by wealth, over time, within a fixed stationary
equilibrium — is a ready-made template for my trade-liberalization shock.

- **Concretely:** shock the model with a fall in trade costs, simulate
  cohorts of workers whose firms lose export status, track earnings/wealth/
  sector by pre-shock wealth quartile.
- **Why it matters:** turns my static comparative-statics exercise into a
  dynamic, distributional one — arguably a more distinctive contribution
  than either paper offers alone.

## One device to keep, one limitation to flag
- **Keep — mutual fund:** pooled firm ownership (shared with both papers)
  quietly removes any *financial* channel of inequality — no one gets rich
  just by owning more exporter equity. Worth stating explicitly, since it
  isolates my labor-market channel from a confound other papers do allow.
- **Flag — fixed interest rate:** Kaas et al.'s floating rate roughly
  doubles the output effect of their UI cut through capital-market
  amplification. My small-open-economy assumption fixes the rate, so I
  won't capture that channel — a legitimate simplification, but name it as
  one rather than leaving it implicit.

## Bottom line
Kaas et al. doesn't change my modeling choice — it strengthens the case for
it, sharpens my justification for skipping age, hands me a concrete
event-study design to steal for the trade shock, and flags two honest scope
boundaries (no on-the-job search, no capital-market amplification) I should
name up front rather than leave for a reviewer to find.
