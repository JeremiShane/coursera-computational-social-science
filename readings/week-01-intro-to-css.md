# Week 1 – Introduction to Computational Social Science

Summaries of key ideas from the first module's readings, followed by themes that run across them. For how these ideas connect to the philosophy notes (Quetelet, Durkheim, Kant, Condorcet, Popper), see [Computational social science in the digital age](../notes/topics/css-digital-age.md).

**Readings**

- Salganik (2017). [*Bit by Bit: Social Research in the Digital Age*](https://www.bitbybitbook.com/en/1st-ed/preface/). Princeton University Press. ([TEDx talk](https://www.youtube.com/watch?v=2pj95xXHN2g), not summarized here)
- Lazer et al. (2009). [Life in the network: the coming age of computational social science](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2745217/). *Science*, 323(5915), 721–723.
- Hilbert et al. (2019). [Computational Communication Science: A Methodological Catalyzer for a Maturing Discipline](https://ijoc.org/index.php/ijoc/article/view/10675). *International Journal of Communication*, 13, 23.
- Hilbert & López (2011). [The World's Technological Capacity to Store, Communicate, and Compute Information](http://www.martinhilbert.net/WorldInfoCapacity.html). *Science*, 332(6025), 60–65.
- John Oliver (2016). [Scientific Studies](https://www.youtube.com/watch?v=0Rnq1NpHdmw). *Last Week Tonight* (HBO).

---

## 1. Salganik (2017), *Bit by Bit*

**Main idea:** The digital age doesn't replace traditional social research. It extends it. The best work combines old methods (surveys, experiments) with new data sources and tools.

**Key concepts:**

- **Readymades vs. custommades.** Salganik borrows Duchamp's "readymades" (found objects shown as art) as a metaphor. Big data is usually *repurposed*: it was made by companies or governments for another purpose. Custommade data (surveys, experiments) is designed to answer a research question. Good work often combines the two.
- **Ten characteristics of big data:**
  - *Generally helpful:* big; always-on (so you can study unexpected events and change over time); nonreactive (people don't know they're being studied).
  - *Generally problematic:* incomplete; inaccessible; nonrepresentative; drifting (the population, behaviour and system change over time); algorithmically confounded (platform design shapes behaviour, e.g. Facebook's "friend of friends" suggestions); dirty (bots, spam); sensitive.
- **Observing behaviour** supports three strategies:
  1. Counting things.
  2. Forecasting and nowcasting. Google Flu Trends is the cautionary tale: it worked at first, then failed through overfitting and drift.
  3. Approximating experiments through natural experiments and matching.
- **Asking questions.** Surveys still matter because big data misses internal states like attitudes and intentions.
  - *Total survey error* splits error into representation errors and measurement errors.
  - *Non-probability samples* can be adjusted with methods like MRP (the Xbox election poll).
  - *Enriched asking* links survey answers to digital records.
  - *Amplified asking* uses machine learning to extend a small survey to a large population (Blumenstock predicted wealth in Rwanda from phone records).
  - *Wiki surveys* are open-ended, collaborative surveys.
- **Running experiments:**
  - Two dimensions: lab vs. field, and analog vs. digital.
  - Look beyond the average treatment effect to validity, heterogeneity of effects, and mechanisms.
  - Two ways to run them: build your own (MusicLab, on social influence and song popularity) or partner with the powerful (tech companies).
  - Digital experiments can have *zero variable cost*: once built, each extra participant costs almost nothing.
  - Ethical design follows the "3 Rs": replace, refine, reduce.
- **Mass collaboration:** human computation (Galaxy Zoo), open calls (Netflix Prize, Foldit), distributed data collection (eBird).
- **Ethics:**
  - Four principles: respect for persons, beneficence, justice, respect for law and public interest.
  - Two frameworks: consequentialism and deontology.
  - Hard cases: Facebook's Emotional Contagion study, Tastes, Ties and Time, Encore.
  - Privacy as *contextual integrity*: whether an information flow fits the norms of its context, not a simple public/private split.
  - Researchers have growing power over participants and the rules haven't kept up, so they must act under uncertainty.

---

## 2. Lazer et al. (2009), "Life in the Network"

**Main idea:** The founding manifesto of the field. Digital traces (email, phone calls, location, online interactions, sensors like "sociometers") make it possible to study individuals and groups at scale, over time, and as networks.

**Potential value for society:**

- Observe real behaviour and interaction together, not snapshots from one-off surveys.
- New questions become answerable: how networks change over time, how information and disease spread, face-to-face interaction patterns, how organisations and societies work as systems.

**Obstacles:**

- **Paradigm and skills.** Social science was built on scarce data. Computer science has the tools but not the social theory, and few people are trained in both.
- **Institutions.** Universities aren't set up for cross-disciplinary work; IRBs and funding structures lag behind.
- **Data access.** Most data sits with companies and governments. The authors warn of a two-tier world: a private CSS inside firms and agencies, and an academic CSS starved of data.
- **Privacy.** Anonymisation is weak: the AOL search logs and the Netflix Prize data were both re-identified. One major breach could cause a backlash against the whole field, so the authors call for technical safeguards and self-regulation.

---

## 3. Hilbert et al. (2019), "Computational Communication Science"

**Main idea:** Communication research has relied on limited data and weak, scattered theory. Computational methods can act as a *catalyst*, much as new instruments (the telescope, the microscope) changed other sciences. Many co-authors each contribute a perspective.

**Opportunities (main method families):**

- Digital footprints / big data: observing communication behaviour directly.
- Machine learning and natural language processing: automated content analysis at scale.
- Network science: communication as structure and flow.
- Computer simulation / agent-based models: testing theory by building artificial societies.
- Online experiments.

**Challenges:**

- Theory vs. data-driven work: the authors push back on the "end of theory" idea; methods should serve explanation.
- Data access, increasingly controlled by platforms.
- Training gaps in curricula.
- Interdisciplinary friction with computer science.
- Reproducibility and transparency.
- Ethics and privacy.

---

## 4. Hilbert & López (2011), "The World's Technological Capacity…"

**Main idea:** Measures the world's information capacity across 60 analog and digital technologies from 1986 to 2007, normalising everything to *optimally compressed bits* so unlike technologies can be compared.

**Key findings (2007):**

| Capacity | Amount |
|---|---|
| Storage | ~295 exabytes |
| Broadcast (one-way: TV, radio) | ~1.9 zettabytes |
| Telecommunication (two-way) | ~65 exabytes |
| General-purpose computing | ~6.4 × 10¹⁸ instructions per second |

**Annual growth rates:** computing ~58%, telecommunication ~28%, storage ~23%, broadcast ~6%.

**The digital transition:** under 1% of stored information was digital in 1986; digital overtook analog around 2002 (a candidate start date for the "digital age"); ~94% was digital by 2007.

**Why it matters:** It quantifies the data deluge that makes CSS possible, and shows that information capacity is unequally distributed: a digital divide measured in bits rather than device counts.

---

## 5. John Oliver (2016), *Scientific Studies*

**Main idea:** A comedy segment on why "a new study says…" headlines are often unreliable.

- **Publication bias:** journals and careers reward surprising, novel results.
- **p-hacking:** slicing the data until something becomes "significant."
- **Little reward for replication**, so false findings persist.
- **Small samples and mouse studies** presented as if they apply to people.
- **Exaggerated press releases** and a media game of "telephone" that turns hedged findings into confident claims.
- **Industry-funded research.**
- **Cherry-picking:** choosing studies that confirm what you already believe ("science is not a buffet").

**Relevance to CSS:** Big data makes these problems *worse*. With millions of rows and thousands of variables, spurious "significant" results are easy to find. Pre-registration, replication, open data and humility about correlation matter more, not less.

---

## Themes across the readings

| Theme | Where it appears |
|---|---|
| The data revolution is real and measurable | Hilbert & López (scale), Lazer (opportunity), Salganik (always-on readymades) |
| Big data ≠ good data | Salganik's ten characteristics, Google Flu Trends, Oliver on bad inference |
| Combine old and new methods | Salganik (readymades + custommades), Hilbert et al. (methods serve theory) |
| Data access and power asymmetry | Lazer (private vs. academic CSS), Hilbert et al. (platform control) |
| Privacy and ethics are central | Lazer (re-identification), Salganik (principles, contextual integrity) |
| Theory still matters | Hilbert et al. (against the "end of theory"), Oliver (replication and context) |
| Interdisciplinary training gap | Lazer, Hilbert et al., Salganik (written for both social and data scientists) |

**In one line:** Computational social science offers far more data and new methods, but the payoff depends on good design, theory, ethics and fair access to data, not on volume alone.
