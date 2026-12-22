# Additional readings: machine learning on people, insects and the future of AI

Three supplementary course materials. Together they show machine learning reading people's minds from their words, counting insects from wingbeats, and a popular film's case that AI may outrun our control.

**Readings**

- IBM, [The Science Behind the Service](https://cloud.ibm.com/docs/services/personality-insights?topic=personality-insights-science#science): documentation for IBM Watson Personality Insights. *The service was discontinued on 1 December 2021, and the page may no longer load.*
- Sarah Nightingale (UC Riverside), ["Big data for little creatures"](https://medicalxpress.com/news/2016-10-big-creatures.html), *Medical Xpress*, 11 October 2016 ([PDF copy](https://medicalxpress.com/news/2016-10-big-creatures.pdf)). Christian Shelton, Eamonn Keogh and colleagues on machine learning for entomology.
- Chris Paine (dir.), [*Do You Trust This Computer?*](http://doyoutrustthiscomputer.org/) (documentary, 2018, 78 min).

---

## 1. IBM Watson Personality Insights: "The Science Behind the Service"

**Main idea:** A commercial API that inferred a person's personality from their writing (tweets, emails, blogs) and sold the profile for marketing, recruiting and personalisation. The documentation explains the psychology and machine learning behind it.

**Three models in the output:**

- **Big Five** personality traits: openness, conscientiousness, extraversion, agreeableness and emotional range (neuroticism). Each has six facets, for 30 in total.
- **Needs** (12): excitement, harmony, curiosity, ideal, closeness, self-expression, liberty, love, practicality, stability, challenge and structure. These are presented as what makes a product appealing.
- **Values** (5), based on Schwartz's theory of basic values: self-transcendence, conservation, hedonism, self-enhancement and openness to change.
- **Consumption preferences:** later versions also estimated how likely a person was to, for example, prefer certain music, buy on impulse, or respond to brand names.

**How it worked:**

- **Closed vocabulary (early versions):** counted words in psychological categories, as LIWC does (Pennebaker), then linked the counts to personality.
- **Open vocabulary (later versions):** turned every word into a GloVe word embedding (a vector learned from co-occurrence patterns) and trained a machine-learning model on people who had both written text and taken personality questionnaires. This follows Schwartz et al. (2013), who analysed 75,000 Facebook volunteers and found that data-driven vocabularies predict better than fixed word lists.
- **Scores were percentiles** relative to a sample population, with confidence intervals. The service warned against using profiles with too little text. IBM advised a few thousand words for reliable results, and accuracy levelled off beyond that.

**How accurate:** For English, independent reviews report an average mean absolute error of about 0.12 and an average correlation of about 0.33 with questionnaire scores across the five traits. A correlation of 0.3 is typical for personality-from-text research: useful for groups, weak for any single person.

**What to take away:**

- Personality *can* be predicted from digital traces, which is amplified asking (Salganik) applied to the mind.
- At r ≈ 0.33, the prediction explains only about 10% of the variance in a person's score. Individual profiles are noisy, even though the output looks precise.
- The training data (volunteers on social media) are nonrepresentative and drift over time, two of Salganik's ten characteristics.
- The same methods were at the centre of the Cambridge Analytica controversy, after Kosinski, Stillwell and Graepel (2013) showed that Facebook likes predict personality.
- IBM shut the service down in 2021, saying it had been "frozen" for several years. A commercial tool's methods and data are not open to replication.

---

## 2. Machine learning for entomology (UC Riverside, 2016)

**Main idea:** Big data and machine learning can transform the study of insects. UC Riverside launched the **NRT in Integrated Computational Entomology (NICE)**, a graduate programme it describes as the first of its kind worldwide.

**People:** Eamonn Keogh (computer science, programme lead), **Christian Shelton** (computer science, machine learning), Erin Wilson Rankin and Anupama Dahanukar (entomology) and Daniel Jeske (statistics).

**Key figures:**

- **$3 million** from the National Science Foundation's Research Traineeship programme, funding at least **80 graduate students**. Biology students learn computing, and engineering students learn entomology and ecology.
- Keogh's team built **low-cost wireless sensors** that classify insect species from their flight with **up to 99.9% accuracy**.
- Over about three years, dozens of sensors collected **tens of millions of data points**, more than all earlier work in the field combined, according to the article.
- There are at least **950,000** known living insect species. They spread diseases such as Zika and malaria, cause billions of dollars of crop damage a year, and pollinate crops.

**Applications:**

- Tracking Zika-carrying mosquitoes in real time with smart traps, one built with Microsoft, so health agencies can act quickly and plan for outbreaks.
- Telling farmers precisely when to spray, and texting them when a harmful insect starts multiplying.
- Video analysis of insect behaviour, and sequencing mosquito DNA to find genes linked to which hosts they bite.

**Relevance to CSS:**

- The same pipeline (sensor → big data → classifier) is used on people. Insects make a useful contrast because they raise no consent or privacy issues, and their behaviour isn't changed by being observed or by the algorithm.
- The programme exists because the skills split Lazer et al. (2009) describe is found in other sciences too. The fix is training people across disciplines.
- Counting and classifying at scale is Salganik's "counting things" strategy. Moving from counts to action (when to spray) is nowcasting.

---

## 3. *Do You Trust This Computer?* (Chris Paine, 2018)

**Main idea:** A documentary on the promise and, above all, the dangers of artificial intelligence. Science fiction has long warned about machine intelligence. The film argues that self-learning systems are already reshaping work, medicine, news and war, faster than society can respond.

**Who:** Directed by Chris Paine (*Who Killed the Electric Car?*), written by Mark Monroe, and dedicated to Stephen Hawking. Interviewees include Elon Musk, Ray Kurzweil, Andrew Ng, Rana el Kaliouby (Affectiva), Hiroshi Ishiguro, Jerry Kaplan, John Markoff, Shivon Zilis, D. Scott Phoenix, Jonathan Nolan (*Westworld*) and **Michal Kosinski**, the psychologist whose research links it to the IBM reading. Musk paid for free streaming on Vimeo on its release weekend in April 2018.

**Main themes:**

- **Data and persuasion:** platforms collect vast amounts of personal data and feed it back as targeted ads and news feeds. Kosinski's personality prediction and Cambridge Analytica feature.
- **Jobs and automation:** from factory work to medical diagnosis.
- **Autonomous weapons** and military AI.
- **AI-driven "fake news" feeds** and their effect on democracy.
- **Superintelligence and control:** Musk warns that a digital superintelligence could become a permanent dictator, since unlike a human one it would never die.
- **Black boxes:** systems that learn in ways even their builders can't fully explain.

**Reception:** Mixed. Critics found it thought-provoking, but also sprawling, alarmist and short on technical detail. One *Motherboard* review said it taught the reviewer nothing about AI.

**Relevance to CSS:**

- It is the public-facing side of Lazer's warning about a private CSS: firms holding the data and models know more about society than academic researchers do.
- It raises the ethics questions from Salganik (respect for persons, informational risk) at the scale of whole societies.
- Read critically, it is also a case study in the science communication problem John Oliver mocks: expert sound bites and dramatic music standing in for evidence.

---

## Themes across the three

| Theme | Where it appears |
|---|---|
| Machine learning turns traces into classifications | Personality from words (IBM), species from wingbeats (UCR) |
| Accuracy depends on what you classify | 99.9% for insect species vs. r ≈ 0.33 for human personality |
| People react to being measured; insects don't | Reactivity, algorithmic confounding and consent apply to IBM, not to sensors |
| Commercial and private control of data and models | IBM's closed service and its shutdown; the film on platforms; Lazer's private CSS |
| Prediction as power | Targeted persuasion (Kosinski, Cambridge Analytica); Musk's "immortal dictator" |
| Training across disciplines | UCR's NICE programme; Lazer and Hilbert et al. on skills gaps |

**In one line:** Machine learning can classify almost anything from digital traces, but how accurate, how fair and how dangerous it is depends on whether the subjects are insects or people, and on who owns the model.

For how these readings connect to the philosophy notes, see [Computational social science in the digital age](../notes/topics/css-digital-age.md#machine-learning-on-people-from-the-additional-readings).
