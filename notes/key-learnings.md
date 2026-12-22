# Key learnings

A one-page synthesis across the topics. Details are in [topics/](topics/), the [CSS topic](topics/css-digital-age.md) and the [Week 1 readings](../readings/week-01-intro-to-css.md).

## Across the series

1. **Two levels of description.** Kant separates the agent as part of nature from the agent as free. Durkheim separates the predictable rate from the unpredictable individual. The same split runs through CSS: individual behaviour vs. aggregate pattern.
2. **Emergence is the common thread.** Kant's unsocial sociability, Smith's invisible hand, Rousseau's general will, Durkheim's social facts and Schelling's segregation all describe outcomes no individual intended. Agent-based modelling is the tool built for studying this.
3. **Emergence can go either way.** Self-interest yields efficient markets under some rules and collapse or segregation under others. The question is *which rules*, not *whether*. Gode & Sunder's random traders suggest the good hand can sit in a market's structure more than in its traders' intelligence.
4. **The self is socially formed.** Smith's impartial spectator, Rousseau's *amour-propre* and Durkheim's integration all locate the individual inside social relations. This favours dialogical over monological moral reasoning.
5. **Fallibilism needs a floor.** Revisable rules still need some minimal standard (fair, inclusive, uncoerced agreement; a right to leave; freedom from torture) to tell improvement from change.
6. **Independence matters for collective judgment.** The Condorcet jury theorem makes Rousseau's distrust of factions testable, and links it to modern work on crowds, diversity and echo chambers.
7. **Gradual change can produce a change in kind.** Hegel's nodal line, Engels's quantity-into-quality law and Marx's minimum size of capital are early versions of threshold and tipping-point models (Granovetter, Schelling, Centola). As a slogan the law is hard to falsify; as a model with a stated threshold, it can fail, which answers Popper.
8. **Classic texts are often misread.** "Invisible hand = markets always work" is a 20th-century gloss; Smith used the phrase three times, with caveats. Likewise, Engels's "metaphysical" means static, non-dialectical thinking, not the reverse.

## Methods

9. **Forecasting isn't explaining.** Stable aggregates can come from the law of large numbers alone. Evidence for a theory comes from group differences and responses to shocks.
10. **Beware the ecological fallacy.** Group-level correlations don't prove individual-level relationships.
11. **Data are social products.** How a society classifies and records something (Durkheim's suicide statistics, platform data) shapes what you can find.
12. **Big data ≠ good data.** It is big, always-on and nonreactive, but also incomplete, nonrepresentative, drifting and algorithmically confounded (Salganik). Combine readymade and custommade data.
13. **Models must not be circular.** A model built to produce a result proves nothing; calibrate against real benchmarks and let outcomes emerge.
14. **Ethics and access are part of the method.** Privacy as contextual integrity; re-identification risk; companies' control of data (Lazer, Salganik).
15. **Measure distribution as well as efficiency.** An outcome can be efficient and very unequal; decide in advance which welfare measures count (surplus, Gini, satisfaction).

## From the course readings

16. **The data revolution is measurable.** Digital storage overtook analog around 2002 and was about 94% of the total by 2007. Computing capacity grew fastest, at about 58% a year (Hilbert & López).
17. **The second data revolution echoes the first.** The early-19th-century flood of statistics led to Quetelet, statistical fatalism and Durkheim. Digital traces bring back the same questions about prediction and freedom, now down to the individual.
18. **Prediction can fail silently.** Google Flu Trends worked until search behaviour and Google's algorithm drifted. A forecast without a mechanism doesn't warn you when it stops working.
19. **Social influence breaks independence.** In MusicLab, seeing others' choices made success more unequal and less predictable. That is the same condition the Condorcet jury theorem and the wisdom of crowds depend on.
20. **Bad incentives produce false findings.** Publication bias, p-hacking and lack of replication (John Oliver) get worse with big data, where spurious significance is cheap. The remedies are pre-registration, replication, open data and models that state in advance what would show them wrong (Popper).
21. **Research ethics combines Kant and consequences.** Respect for persons is Kantian, and beneficence is consequentialist. Salganik argues researchers need both, and must decide under uncertainty.

## From the labs

22. **If you can copy-paste it, you can scrape it.** A scraper automates what you could do by hand, so doing a few rows by hand first is how you design the dataset ([scraping](topics/web-scraping-platform-data.md)).
23. **The instrument shapes the data.** The browser profile, sign-in, ad blockers and apparent location all change what a platform shows. Record them, as you would calibrate a measuring device.
24. **Every scrape is a dated snapshot.** Recommendations change within seconds, and scrapers break when platforms redesign. Date the data and keep the setup reproducible ([scraper guide](../code/data-collection/youtube-web-scraper.md)).
25. **Structure decides what pairs with what.** A dataset's rows come from how selectors are nested: group fields inside a container, or titles and links won't line up.
26. **APIs and pages hold different data.** The official API is stable but narrower (no recommendations); scraping reaches what users see but breaks easily. That gap is Lazer's power asymmetry in practice.

## From the additional readings (machine learning on people)

27. **Predicting people from text works, weakly.** Personality-from-language models reach correlations around 0.3 with questionnaires (about 10% of variance). That is useful for groups and unreliable for individuals, even when the output looks precise.
28. **What you classify sets the ceiling.** Insect species from wingbeats: up to 99.9%. Human personality from words: r ≈ 0.33. People react to measurement and give their words meaning, and insects don't. Social data are harder in kind, not just in amount.
29. **Open vocabularies beat fixed dictionaries.** Data-driven features (word embeddings, Schwartz et al. 2013) predict better than hand-built word categories (LIWC), but are harder to interpret. Accuracy is traded for explanation.
30. **Prediction is power.** Personality targeting (Kosinski; Cambridge Analytica) shows that the risk of prediction is less about free will than about who holds the model and uses it to steer people.
31. **Closed models can't be replicated.** IBM's service was proprietary, then discontinued. Science built on a commercial black box can't meet Popper's or the replication movement's standards.
