# Computational Social Science (Coursera)

Notes, reading summaries, project ideas and code from studying **computational social science**. The notes connect the course to philosophy and social theory: Kant, Rousseau, Adam Smith, Durkheim and Marx, and what they say about free will, social regularity, emergent order and tipping points. They also connect these thinkers to the field's founding readings on digital data, ethics and replication, and to hands-on data collection from platforms like YouTube.

**The thread through everything:** how individual freedom relates to social regularity, and when uncoordinated individual choices add up to good or bad collective outcomes.

## Start here

- [Subjects covered](notes/sessions.md): session log
- [Key learnings](notes/key-learnings.md): one-page synthesis
- [Open questions and discussion points](notes/open-questions.md)
- [Project ideas](projects/README.md)

## Repository layout

```
.
├── notes/
│   ├── topics/                 One file per subject
│   ├── sessions.md             Subjects covered, by date
│   ├── key-learnings.md        Synthesis across topics
│   ├── concepts-and-theories.md  Glossary
│   ├── positions.md            Where my own view landed
│   └── open-questions.md       Discussion points
├── readings/                   Summaries of course readings
├── resources/
│   ├── people.md               Authors and figures
│   ├── reading-list.md         Recommended study path
│   └── links.md                Free texts, encyclopedias, datasets, tools
├── projects/                   Research and modelling project ideas
└── code/                       Notebooks and scripts
```

## Topics

| Topic | Key ideas |
|---|---|
| [Kant on free will](notes/topics/kant-free-will.md) | Third Antinomy, phenomena/noumena, autonomy, Wille/Willkür, radical evil, *Perpetual Peace*, unsocial sociability |
| [Fallibilism, social contract, pluralism and democracy](notes/topics/pluralism-exit-democracy.md) | Epistemic humility, dialogical ethics, value pluralism, exit/voice, network of fit, polarization and backsliding |
| [Durkheim on predicting suicide rates](notes/topics/durkheim-suicide-rates.md) | Social facts, integration and regulation, statistical fatalism, ecological fallacy |
| [Adam Smith and the invisible hand](notes/topics/adam-smith-invisible-hand.md) | Three uses of the phrase, impartial spectator, good hand vs. bad hand |
| [Rousseau](notes/topics/rousseau-social-contract.md) | General will, *amour-propre*, Condorcet jury theorem |
| [Computational social science in the digital age](notes/topics/css-digital-age.md) | Readymades vs. custommades, ten characteristics of big data, the world's information capacity, obstacles and ethics, replication; links to Quetelet, Durkheim, Condorcet and Popper |
| [Web scraping and platform data](notes/topics/web-scraping-platform-data.md) | Copy-paste rule, sitemaps and selectors, page → link → detail, snapshots, personalization and location, scraping vs. APIs; recommendation as sorting |
| [Marx and Engels: quantity into quality](notes/topics/marx-quantity-into-quality.md) | Three laws of dialectics, dialectics vs. "metaphysics", Hegel's nodal line, minimum size of capital, threshold models |

## Course readings

- [Week 1 – Introduction to Computational Social Science](readings/week-01-intro-to-css.md): Salganik (2017), Lazer et al. (2009), Hilbert et al. (2019), Hilbert & López (2011), John Oliver (2016)
- [Additional readings – machine learning on people, insects and the future of AI](readings/additional-ml-personality-insects-ai.md): IBM Personality Insights, machine learning for entomology (UC Riverside), *Do You Trust This Computer?* (2018)

## Projects

- [Pluralism and democracy: which comes first?](projects/pluralism-and-democracy.md)
- [Durkheim's stable rates: an agent-based model](projects/durkheim-stable-rates.md)
- [Good hand, bad hand: same agents, different rules](projects/good-hand-bad-hand.md)
- [Rousseau meets Condorcet](projects/rousseau-meets-condorcet.md)
- [Quantity into quality: can we see the tipping point coming?](projects/quantity-into-quality-tipping-points.md)
- [YouTube recommendation networks](projects/youtube-recommendation-networks.md)
- [Smaller modelling ideas](projects/README.md#smaller-modelling-ideas)

## Resources

- [Authors and figures](resources/people.md)
- [Concepts and theories](notes/concepts-and-theories.md)
- [Reading list](resources/reading-list.md)
- [Public links](resources/links.md)
- [Code setup](code/README.md)
- [YouTube scraper guide](code/data-collection/youtube-web-scraper.md) (Web Scraper extension, current YouTube layout)
