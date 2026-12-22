# Project idea: Good hand, bad hand — same agents, different rules

*Status: idea. Background: [notes/topics/adam-smith-invisible-hand.md](../notes/topics/adam-smith-invisible-hand.md).*

**Research question:** When do decentralized, self-interested choices add up to good collective outcomes, and when to bad ones? Main hypothesis: **the hand is in the institutions, not the people.** Keep agents identical (self-interested, limited information, simple rules) and vary only the structure they act within.

**Model sketch: three settings, one agent population:**
1. **Market (expected good hand):** double auction, as in Gode & Sunder. Measure allocative efficiency (share of possible gains from trade realized).
2. **Commons (expected bad hand):** a shared resource that regrows over time (e.g., a fishery); each harvest imposes unpriced costs on others. Classic result: overharvesting and collapse.
3. **Sorting (expected bad hand):** Schelling-style relocation by mild neighbourhood preferences. Measure segregation (dissimilarity index) and agent satisfaction.

**Unifying metric:** the **price of anarchy** (from algorithmic game theory): welfare from decentralized choice divided by the welfare a perfect planner could achieve. Near 1 = good hand; low = bad hand. Also track the **Gini coefficient**: an outcome can be efficient but very unequal, and Smith's landlord passage was about distribution.

**Experiments:**
1. **Remove the rationality:** run each setting with random (zero-intelligence), adaptive-learning and strategic agents. Prediction: market efficiency holds even with random agents; smarter agents don't fix the commons and may worsen it.
2. **Externality dial:** a 0–1 parameter for how much each action affects people outside the transaction. Sweep it in every setting and plot the price of anarchy. Smooth decline, or a tipping point?
3. **Collusion (Smith's own warning):** let sellers communicate and form cartels with some probability; measure the efficiency loss.
4. **Moral sentiments vs. institutions:** fix the commons either with an "impartial spectator" term (agents care about approval or reputation) or with Ostrom-style rules (monitoring, graduated sanctions, local rule-making). Which works better, how much of each is needed, and do they reinforce or replace each other?
5. **Exit and sorting (links to the network-of-fit idea in [positions](../notes/positions.md)):** agents choose among communities with different rules (Tiebout). Does sorting give a good hand (good matches) or a bad one (segregation, echo chambers)? What decides which?
6. **Information quality:** noisy or stale price signals. When does the market stop coordinating, and do bubbles appear?

**Validation:** Vernon Smith's 1962 lab markets and Gode & Sunder's efficiency figures (market); Ostrom's common-pool lab experiments and field cases (commons); known Schelling results and real census dissimilarity indices (sorting). Check against benchmarks rather than tuning parameters to fit.

**Tools:** Python with Mesa and NetworkX.

**Key challenges:**
- Define welfare in advance: total surplus, Gini and satisfaction can disagree; don't pick the flattering one afterwards.
- Avoid circularity (as with the Durkheim model): a commons built to collapse proves nothing. Keep regrowth rates and payoffs realistic and let outcomes emerge.
- Make "institutions" concrete: each must be a specific rule (who can trade, what is observed, what is punished), not a label.

**Starting readings:** Gode & Sunder, "Allocative Efficiency of Markets with Zero-Intelligence Traders" (*Journal of Political Economy*, 1993); Vernon Smith, "An Experimental Study of Competitive Market Behavior" (*JPE*, 1962); Ostrom, *Governing the Commons* (1990); Schelling, *Micromotives and Macrobehavior* (1978); Roughgarden & Tardos, "How Bad Is Selfish Routing?" (2002), plus Braess's paradox; Epstein & Axtell, *Growing Artificial Societies* (1996), the Sugarscape model with emergent trade.
