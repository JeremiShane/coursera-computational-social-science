# Web scraping and platform data

How to turn a web page into a dataset, what that data can and can't tell us, and how this ties to the philosophy and CSS notes. Practical steps for the YouTube lab are in the [scraper guide](../../code/data-collection/youtube-web-scraper.md).

## Key ideas

- **If you can copy-paste it, you can scrape it.** A scraper automates what a person could do by hand in a browser. Anything behind a login, paywall or privacy setting is out of reach unless the platform offers an API. Doing a few rows by hand first is the best way to design the database: decide the variables before you automate.
- **A scraper reads the page's structure, not its look.** Web pages are built from nested, labelled elements (the DOM). Point-and-click tools find the label shared by the items you click, then select every element with that label. This works best on pages with one homogeneous structure (a channel's Videos grid) and worst on mixed layouts (a channel's Home page with sideways rows).
- **The sitemap is a map, and every map is an abstraction.** In Web Scraper, a *sitemap* is a tree of selectors that tells the scraper where to go and what to collect. Like any map, it keeps only what matters for the question.
- **Page → link → detail page.** The core pattern: collect links on a listing page (featured videos), follow each one, and collect fields on the destination (its recommended videos). The result is a two-level dataset where each featured video repeats once per recommendation.
- **Keep related fields together with a container.** If two fields each collect many values side by side (titles and links), the tool may not pair them up by position. Selecting each repeated item as a container first (an *Element* selector), then the fields inside it, keeps each title with its own link.
- **You only get what has loaded.** Modern platforms load more content as you scroll. A scraper sees only what is on the page at the moment it reads it.
- **Each scrape is a snapshot.** Recommendations changed between two visits ten seconds apart in the lab video. A dataset records one moment and must be dated.
- **The browser is part of the instrument.** Being signed in personalizes results; ad blockers (including system-wide ones like a VPN's threat protection) change page structure; the apparent location (VPN on or off, which server) changes what YouTube shows. A clean, signed-out browser profile and a recorded location are the equivalent of calibrating an instrument.
- **Scraping is brittle; APIs are stable but narrower.** Platforms redesign pages often. In 2025–26 YouTube replaced its older video-card markup with `yt-lockup-view-model`, which broke many scrapers and tools. Official APIs (YouTube Data API) are more stable but cover less; YouTube's API no longer offers related videos, so the recommendation sidebar can only be collected by scraping.
- **No-code tools vs. code.** A browser extension like Web Scraper is the fastest way to learn the logic and do a one-off job. For repeated or larger collection, Python (YouTube Data API for metadata, Playwright for pages, pandas and NetworkX for analysis) is easier to reuse, fix and combine with analysis.

## What the lab produced

- A two-level scraper: channel Videos page → each featured video → its recommended videos. Columns: featured title and link, recommended title and link.
- **National Geographic, 21 Dec 2026:** 599 records, about 30 featured videos × about 20 recommendations each, close to the lab demo's 577 for The Young Turks.
- **Stories channel:** the assigned link now opens a channel renamed *Six-min Story Archive*, with no Videos tab and every video posted by another channel, Seeker. Its "featured videos" have to be taken from the Home page rows. Whose recommendations we then observe (Seeker's, not the Stories channel's) is a measurement question in itself.

## Connections to the other topics

- **Readymade data, built by hand.** Scraped platform data is a textbook *readymade* (Salganik): collected by YouTube for its own purposes and repurposed for research. It inherits all ten characteristics: big and always-on, but incomplete, drifting and algorithmically confounded. See [CSS in the digital age](css-digital-age.md).
- **Data are social products, again.** The recommendation list is produced by the system we want to study. Like Douglas's point about coroners and suicide statistics, what gets recorded depends on the recorder. See [Durkheim](durkheim-suicide-rates.md).
- **Snapshots vs. stable rates.** One scrape is noisy; Durkheim's insight was that aggregates over many observations can be stable even when each case isn't. Repeated scrapes over time could show which parts of the recommendation network are stable and which churn.
- **Recommendation as sorting.** A recommendation network is a sorting mechanism, the platform version of Schelling's segregation and Tiebout's voting with your feet. Whether it builds a healthy network of fit or echo chambers is open question 7. See [pluralism and exit](pluralism-exit-democracy.md) and the [YouTube recommendation networks project](../../projects/youtube-recommendation-networks.md).
- **Independence and crowds.** If recommendations funnel viewers toward the same videos, they weaken the independence that the Condorcet jury theorem and MusicLab show collective judgment depends on. See [Rousseau](rousseau-social-contract.md).
- **Ethics and access.** Contextual integrity (Nissenbaum) asks whether a data flow fits its context. Public video titles are low-risk; comments and user profiles are not. Platform terms often restrict automated collection, and the power asymmetry Lazer described (companies hold the data) shows up directly: the API offers less than the page.

## Discussion points

See open questions 26–31 in [open questions](../open-questions.md#data-collection-and-platforms).
