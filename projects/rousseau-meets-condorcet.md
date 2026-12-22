# Project idea: Rousseau meets Condorcet — factions and the general will

**Background:** [Rousseau notes](../notes/topics/rousseau-social-contract.md) · [pluralism notes](../notes/topics/pluralism-exit-democracy.md)

## Research question

How much loss of voter independence (through factions, correlated opinions, network homophily or echo chambers) can a polity tolerate before majority voting stops tracking the common good? And does deliberation help or hurt?

## Why it matters

Grofman & Feld (1988) read Rousseau's general will through the **Condorcet jury theorem**: if voters are independent and each is more likely right than wrong, a large majority is almost certainly right. Rousseau's hostility to factions and to citizens communicating before they vote then reads as the theorem's **independence condition**.

That turns an old interpretive debate into a testable question. It also bears directly on this repo's open questions about whether sorting into like-minded communities produces echo chambers that undermine the cross-group learning fallibilism needs, and whether pluralism and the general will can coexist.

There is a real tension to test. Rousseau wanted citizens to judge without communicating, while deliberative democrats (Habermas, and the dialogical view in [positions](../notes/positions.md)) think discussion improves judgment. Both can be right under different conditions, and a model can show which conditions.

## Model sketch

- **A binary question with a correct answer** (the "common good"), unknown to agents.
- **Agents** each with individual competence *p* (probability of judging correctly on their own), drawn from a distribution with mean above 0.5.
- **A social network** with adjustable structure: random, small-world, or homophilous clusters.
- **Opinion influence** before voting: agents may copy or weight the views of neighbours, opinion leaders or faction heads, controlled by an influence parameter.
- **Factions:** groups whose members vote as a bloc following one leader, so a faction of 100 behaves like one voter with the leader's competence.
- **Vote** by simple majority and record whether the outcome is correct.

## Experiments

1. **Baseline:** reproduce the jury theorem with fully independent voters. Check that majority accuracy rises toward 1 as group size grows, and falls toward 0 when mean competence is below 0.5.
2. **Faction dial:** vary the share of voters in blocs and the number and size of factions. Find the point where accuracy collapses. Test Rousseau's own fallback (*Social Contract* II.3): if there must be factions, have many small ones rather than a few large ones.
3. **Correlation dial:** instead of hard blocs, add correlated errors (a shared misleading information source). Compare results with Ladha's (1992) analytic results on correlated votes.
4. **Network structure and echo chambers:** hold mean competence fixed and vary homophily. Does clustering into like-minded groups lower accuracy even without formal factions?
5. **Deliberation vs. independence:** let agents exchange *evidence* (which can raise competence) rather than *conclusions* (which only adds correlation). When does talking help, and when does it turn into herding?
6. **Diversity:** vary the spread of competence and the independence of agents' information sources, and compare with Page's diversity-trumps-ability results and Surowiecki's conditions for wise crowds.

## Validation and data

- **Analytic benchmarks:** the classical theorem and its correlated-vote extensions give exact values to check the simulation against.
- **Empirical comparisons:** prediction markets and forecasting tournaments, crowd-estimation experiments, and laboratory studies of social influence on crowd accuracy (e.g., Lorenz et al., *PNAS*, 2011).

## Tools

Python with NetworkX and NumPy, or Mesa for agent-based structure. The core model is small enough for a single notebook in [`../code/simulation/`](../code/README.md).

## Key challenges

- **Is there a "correct answer" in politics?** The model assumes an epistemic view of democracy (a common good that votes can track). Estlund and Waldron (1989) pressed exactly this point in their reply to Grofman & Feld. State the assumption plainly and treat it as a scope limit.
- **Measuring competence and independence** in real electorates is hard. Keep the simulation's claims conditional.
- **Avoid circularity:** a model in which factions are defined as "wrong" proves nothing. Faction leaders should have competence drawn from the same distribution as everyone else.

## Starting readings

Rousseau, *The Social Contract*, Books II.3 and IV.1–2; Grofman & Feld, "Rousseau's General Will: A Condorcetian Perspective" (*American Political Science Review*, 1988); Estlund, Waldron, Grofman & Feld, "Democratic Theory and the Public Interest: Condorcet and Rousseau Revisited" (*APSR*, 1989); Krishna Ladha, "The Condorcet Jury Theorem, Free Speech, and Correlated Votes" (*American Journal of Political Science*, 1992); Surowiecki, *The Wisdom of Crowds*; Page, *The Difference*; SEP entry on [Jury Theorems](https://plato.stanford.edu/entries/jury-theorems/).
