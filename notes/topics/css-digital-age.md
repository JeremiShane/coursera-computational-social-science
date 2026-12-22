# Computational social science in the digital age

The founding ideas of the field, drawn from the Week 1 readings, and how they connect to the other topics in these notes. For reading-by-reading summaries, see [Week 1 readings](../../readings/week-01-intro-to-css.md).

## Key ideas

- **What CSS is.** The study of individuals and groups through digital traces (email, calls, location, online behaviour, sensors) analysed with computational methods, at a scale, depth and time span that surveys can't reach (Lazer et al. 2009).
- **The scale is measurable.** By 2007 the world could store about 295 exabytes (optimally compressed), and about 94% of it was digital. Digital storage overtook analog around 2002. General-purpose computing capacity grew fastest, at about 58% a year (Hilbert & López 2011).
- **Readymades vs. custommades.** Most big data is repurposed: it was collected by companies or governments for other purposes. Research-designed data (surveys, experiments) is custommade. The strongest designs combine the two (Salganik 2017).
- **Big data has two faces.** It is big, always-on and nonreactive, but also incomplete, inaccessible, nonrepresentative, drifting, algorithmically confounded, dirty and sensitive.
- **Four research modes** (Salganik):
  1. Observing behaviour: counting, nowcasting, natural experiments.
  2. Asking questions: total survey error, MRP, enriched and amplified asking, wiki surveys.
  3. Running experiments: digital field experiments with near-zero variable cost.
  4. Mass collaboration: human computation, open calls, distributed data collection.
- **Method families** (Hilbert et al. 2019): digital footprints, machine learning and NLP, network science, simulation and agent-based models, online experiments. Computational methods are presented as a *catalyst* for a field with scattered theory, as the telescope and microscope were for other sciences.
- **Obstacles** (Lazer et al. 2009):
  - Skills split between social science and computer science.
  - Institutions that don't fit cross-disciplinary work.
  - Data held by companies and governments, which risks a private CSS racing ahead of an academic one.
  - Privacy: anonymised data can be re-identified (AOL search logs, Netflix Prize).
- **Ethics** (Salganik):
  - Four principles: respect for persons, beneficence, justice, respect for law and public interest.
  - Two frameworks: consequentialism and deontology.
  - Privacy as contextual integrity.
  - Hard cases: Emotional Contagion; Tastes, Ties and Time; Encore.
- **Reliability** (John Oliver 2016): publication bias, p-hacking, little replication, and press hype. Big data makes spurious "significant" findings cheaper to produce.

## Connections to the other topics

- **The second data revolution echoes the first.** Hacking (*The Taming of Chance*) describes a flood of published statistics in the early 19th century. That flood gave rise to Quetelet's "average man," the statistical-fatalism debate and, later, Durkheim. Digital traces bring back the same questions about prediction and freedom, now at the level of the individual as well as the group. See [Durkheim](durkheim-suicide-rates.md) and [Kant](kant-free-will.md).
- **Data are social products, then and now.** Douglas showed that coroners' and officials' practices shaped recorded suicide rates. Salganik's *algorithmic confounding* and *drift* are the platform-era version: the system that records behaviour also shapes it. See [Durkheim](durkheim-suicide-rates.md).
- **Prediction is not explanation.** Durkheim could forecast a rate without predicting individuals. Google Flu Trends forecast flu without understanding it, and failed when search behaviour and Google's algorithm changed. This bears on the "end of theory" claim (Anderson 2008), which Hilbert et al. reject.
- **Ecological fallacy at scale.** Amplified asking (predicting wealth from phone records) estimates regional patterns well. Applying those predictions to individuals risks the inference error Robinson and Selvin warned about.
- **Ethics frameworks map onto the philosophy.** *Respect for persons* comes from the Belmont Report and echoes Kant's demand to treat people as ends, not merely means. *Beneficence* is consequentialist. Salganik argues that researchers need both, which mirrors the tension between Kant and Hume/Hobbes in [positions](../positions.md).
- **Social influence breaks independence.** In MusicLab (Salganik, Dodds & Watts 2006), letting people see others' downloads made song success both more unequal and less predictable. That is the same independence condition the Condorcet jury theorem needs, and the same mechanism as echo chambers. See [Rousseau](rousseau-social-contract.md) and [the Rousseau–Condorcet project](../../projects/rousseau-meets-condorcet.md).
- **Emergence on networks.** Lazer's call to study networks and collective behaviour is the empirical side of Schelling, Granovetter and the invisible hand. See [Smith](adam-smith-invisible-hand.md) and [Marx: quantity into quality](marx-quantity-into-quality.md).
- **Fallibilism and falsification in practice.** Oliver's critique is a popular version of Popper's demand that claims be able to fail. Pre-registration and replication put that into practice, which is why the [tipping-point project](../../projects/quantity-into-quality-tipping-points.md) states its predictions in advance. See [pluralism and fallibilism](pluralism-exit-democracy.md).
- **Platforms, sorting and pluralism.** Algorithmic recommendation is a sorting mechanism. Whether it produces a good network of fit or echo chambers is the open question about [pluralism and exit](pluralism-exit-democracy.md).

## Machine learning on people (from the additional readings)

See [additional readings](../../readings/additional-ml-personality-insects-ai.md): IBM Personality Insights, machine learning for entomology, and *Do You Trust This Computer?*

- **Quetelet's average man, made personal.** Quetelet described the average person from aggregate tables. Personality APIs claim to describe *you* from your words. Durkheim refused to go from rates to individuals, while these tools start from the individual. At r ≈ 0.33, though, the prediction is closer to a Durkheim-style group tendency than to a portrait of a person.
- **Insects as a control case.** Wingbeat sensors classify species with up to 99.9% accuracy, because insects don't react to being measured, don't change behaviour for the algorithm, and can't consent. The gap between that and r ≈ 0.33 for personality shows what is distinctive about social data: reactivity, algorithmic confounding and the meaning people give their own words.
- **Kant and persuasion.** Targeting messages at predicted personality (Kosinski; Cambridge Analytica) uses people's traits to steer them without their knowledge. In Kant's terms, that treats them merely as means and bypasses their autonomy. It also undermines the independent judgment that Rousseau and Condorcet need for the general will.
- **Freedom and prediction.** If an algorithm can predict your preferences better than your friends can, does that threaten free will? Kant's answer still applies: predictability belongs to the phenomenal, causal view of the self, and moral responsibility belongs to the practical view. The danger is less metaphysical than political: who holds the prediction, and what they do with it.
- **Superintelligence as the invisible hand turned bad.** Musk's "immortal dictator" fear is the bad hand in its extreme form: optimisation that nobody fully controls, pursuing an objective that doesn't match human welfare. The good-hand / bad-hand question (is the hand in the rules or the agents?) applies to AI design too.
- **A commercial black box can't be falsified.** IBM's model was closed, then withdrawn. Popper's test and the replication standards in John Oliver's critique can't be applied to a model nobody outside can inspect.

## Discussion points

See open questions 19–25 and 32–36 in [open questions](../open-questions.md#from-the-course-readings).
