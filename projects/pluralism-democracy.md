# Project idea: Pluralism and democracy — which comes first?

*Status: idea. Background: [notes/topics/pluralism-exit-voice.md](../notes/topics/pluralism-exit-voice.md).*

**Research question:** Does declining pluralism (rising polarization, anti-pluralist parties) *cause* democratic backsliding, does backsliding cause declining pluralism, or do the two reinforce each other in a feedback loop?

**Why it matters:** Cross-country studies show the two move together (e.g., half of 52 perniciously polarized democracies were downgraded), but correlation doesn't show direction. At least one recent study argues democratic crises may drive polarization rather than the reverse.

**Possible approaches (can be combined):**
1. **Panel / time-series analysis:** cross-lagged panel models, Granger-causality tests, or dynamic TSCS models on country-year data, to test whether changes in pluralism predict later changes in democracy, the reverse, or both.
2. **Event studies / natural experiments:** look at sharp shocks (an anti-pluralist party entering government, a court-packing episode, an electoral-system reform) and trace what happens to polarization and democratic quality afterward. Consider difference-in-differences or synthetic control methods.
3. **Agent-based model:** simulate citizens, parties, and institutions with feedback between polarization and institutional erosion. Identify the conditions (e.g., citizens' commitment to democracy, institutional checks, media structure) under which the loop becomes self-reinforcing vs. self-correcting, and compare the simulated patterns with the panel data.
4. **Survey experiments:** test whether exposure to democratic norm violations increases affective polarization, and whether polarization makes voters more willing to tolerate norm violations by their own side.

**Data sources to explore:** V-Dem (including its polarization and liberal-democracy indicators), V-Party (party anti-pluralism scores), Comparative Study of Electoral Systems (CSES), ParlGov, Freedom House, and national election studies.

**Key challenges:** reverse causality and confounders (economic crises, inequality, media change); V-Dem's reliance on expert coding; defining and measuring "pluralism" (polarization vs. anti-pluralist rhetoric vs. diversity of viewpoints vs. institutional pluralism).

**Starting readings:** McCoy & Somer on pernicious polarization; Carnegie's V-Dem polarization analysis (2022); Levitsky & Ziblatt, *How Democracies Die*; Druckman, "How to Study Democratic Backsliding" (IPR working paper, 2023); recent work questioning causal direction (UChicago Data Science Institute); Graham & Svolik (2020) on voters trading democracy for partisanship.

**Data links:** [V-Dem dataset](https://v-dem.net/data/the-v-dem-dataset/) (published under CC BY-SA 4.0; includes V-Party and the episodes-of-regime-transformation data via [v-dem.net/data](https://v-dem.net/data/)).
