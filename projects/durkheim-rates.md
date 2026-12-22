# Project idea: Durkheim's stable rates — an agent-based model

*Status: idea. Background: [notes/topics/durkheim-statistical-regularity.md](../notes/topics/durkheim-statistical-regularity.md).*

**Research question:** How do unpredictable individual events, combined with social structure (integration and regulation), produce stable, group-specific aggregate rates? And under what conditions do shocks shift those rates?

**Why it matters:** This is the free will vs. statistical law puzzle (Kant 1784 → Quetelet → Durkheim → Hacking) made concrete. Stability alone is trivial: the law of large numbers produces it from any fixed probabilities. The real test is whether *structure* can explain (a) differences between groups, (b) responses to shocks, and (c) Durkheim's "too little / too much" (curvilinear) predictions.

**Model sketch:**
- **Agents** with individual propensities drawn from a distribution (the "who" that Durkheim leaves to individual circumstance).
- **Integration** as network structure: number and strength of ties, membership in groups (family, religious community, workplace).
- **Regulation** as the gap between agents' expectations and their outcomes, kept in check by shared norms.
- **Per-period event probability** as a function of individual propensity, integration, and regulation, with penalties at both extremes to test Durkheim's four types.

**Experiments:**
1. **Baseline stability:** how steady is the aggregate rate as population size, and the variance of individual propensity, change?
2. **Group differences:** give groups different network density or norm strength (analogues of Durkheim's Protestant/Catholic, married/unmarried comparisons). Do stable, distinct rates emerge?
3. **Shocks:** test whether economic booms *and* busts both raise rates through anomie, and whether a collective crisis that tightens ties lowers them.
4. **Ecological fallacy demo:** build worlds where group-level correlations differ from individual-level ones, to show Selvin's and Robinson's critique directly.
5. **Measurement layer (Douglas's critique):** add group-dependent misclassification of recorded events and see how much of an observed group gap is a recording artifact.

**Validation and data:** Compare simulated patterns with aggregate data only, such as Durkheim's own tables, the WHO Mortality Database, Eurostat, and CDC WONDER (US). Check stability, group gaps, and responses to recessions.

**Tools:** Python with Mesa and NetworkX, or NetLogo for quick prototyping.

**Key challenges:**
- Avoid a circular model that only returns what was assumed. Make sure outcomes are emergent, not hard-coded.
- Calibrate against real data rather than tuning to fit.
- Keep "integration" and "regulation" measurable.
- Handle the topic with care: work only with aggregate, anonymised data, and frame results around protective social factors.

**Starting readings:** Durkheim, *Suicide* (Books II–III); Hacking, *The Taming of Chance*; Peter Bearman, "The Social Structure of Suicide" (*Sociological Forum*, 1991), a formal reading of integration and regulation; Pescosolido & Georgianna, "Durkheim, Suicide, and Religion: Toward a Network Theory of Suicide" (*American Sociological Review*, 1989); Joshua Epstein, *Generative Social Science* (2006), on "growing" macro patterns from agents.
