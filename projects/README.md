# Project ideas

| Project | Question | Methods |
|---|---|---|
| [Pluralism and democracy: which comes first?](pluralism-and-democracy.md) | Does declining pluralism cause democratic backsliding, the reverse, or a feedback loop? | Panel data, event studies, ABM, survey experiments |
| [Durkheim's stable rates](durkheim-stable-rates.md) | How do unpredictable individual events plus social structure produce stable, group-specific rates? | Agent-based model, aggregate data validation |
| [Good hand, bad hand](good-hand-bad-hand.md) | When do self-interested choices add up to good outcomes, and when to bad ones? Same agents, different rules | Agent-based model across market, commons and sorting settings |
| [Rousseau meets Condorcet](rousseau-meets-condorcet.md) | How much loss of voter independence (factions, echo chambers) can majority voting tolerate before it stops tracking the common good? Does deliberation help or hurt? | Agent-based / network simulation checked against analytic jury theorems |
| [YouTube recommendation networks](youtube-recommendation-networks.md) | Do recommendations build echo chambers or connect channels across topics, and how stable is the network over time and location? | Web scraping, YouTube Data API, network analysis, repeated snapshots |
| [Quantity into quality](quantity-into-quality-tipping-points.md) | Can the point where gradual change becomes a qualitative jump be predicted in advance? A Popper test of the dialectical law | Threshold ABM on networks, early-warning signals, toy economy |

## Smaller modelling ideas

- **Schelling sorting + Hirschman exit/voice:** when do agents leave vs. stay and push for change, and what does that do to diversity and norm change across the network?
- **Axelrod-style culture model with universal "floor" rules:** how do minimum shared constraints affect stable pluralism?
- **p-hacking with big data (new, from the Week 1 readings):** simulate datasets with no true effects, many variables and growing sample sizes. Measure how often flexible analysis finds "significant" results, and how much pre-registration and holdout replication reduce it. A small, quick project that builds habits for the larger ones.
- **MusicLab meets Condorcet (new, from the Week 1 readings):** replicate MusicLab's social-influence result in an agent-based model. Then vary network structure and how visible others' choices are, measuring inequality, unpredictability and crowd accuracy together. Could become a module of the [Rousseau–Condorcet project](rousseau-meets-condorcet.md).

Code for these projects goes in [`../code/simulation/`](../code/README.md).
