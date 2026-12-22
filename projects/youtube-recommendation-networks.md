# YouTube recommendation networks: sorting, echo chambers and stability

**Research question:** What kind of network do YouTube's recommendations build between channels? Do they keep viewers inside a channel's own world (echo chambers) or connect them across channels and topics (a network of fit)? Which parts of that network are stable over time, and which depend on who is watching and from where?

**Why it matters:** This is open question 7 (does sorting into like-minded communities produce echo chambers?) with real data. Recommendation is a sorting mechanism, like Schelling's neighbourhood choices and Tiebout's voting with your feet. It also bears on the Condorcet independence condition: if many viewers are funnelled to the same videos, their judgments stop being independent. The lab already produced the first data: featured videos and their recommendations for two channels.

## Design

1. **Network:** nodes are videos (or channels, aggregated); a directed edge runs from each featured video to each recommended video.
2. **Channels:** start with contrasting channels (e.g., National Geographic vs. Stories/Seeker; news channels across the political spectrum, as in the lab's Young Turks and Fox News example).
3. **Repeated snapshots:** scrape the same channels daily or weekly. Durkheim's lesson: single observations are noisy, but aggregates may be stable. Which recommendations persist?
4. **Viewer conditions as variables, not nuisances:** signed-out clean profile vs. a profile with a watch history; VPN location (Costa Rica vs. US vs. Europe). What the course treats as calibration becomes the experiment.

## Measures

- **Self-loop share:** proportion of recommendations from the same channel.
- **Cross-channel diversity:** number of distinct channels recommended; entropy of the channel distribution.
- **Homophily / assortativity:** do recommendations connect channels of the same topic or political leaning?
- **Concentration:** Gini coefficient of how often each video is recommended (the MusicLab inequality question).
- **Stability:** overlap (Jaccard) between snapshots over time and across locations.

## Tools

- The lab's Web Scraper extension setup for the first datasets ([guide](../code/data-collection/youtube-web-scraper.md)).
- Python for repeated collection: YouTube Data API (titles, channels, views, dates; free daily quota), Playwright for the recommendation sidebar, pandas, NetworkX.

## Key challenges

- **Algorithmic confounding:** the platform changes as we study it; results describe YouTube at a time and place, not human nature (Salganik; Douglas).
- **Brittle scrapers:** page markup changes; keep selectors in one place and log failures.
- **Scale and terms:** check YouTube's terms and university research rules before automated collection; keep requests slow; collect public metadata only, no user data.
- **Channel identity:** reuploads and renamed channels (Stories → Six-min Story Archive, videos posted by Seeker) make "whose recommendations" ambiguous.

**Starting readings:** Salganik, *Bit by Bit*, ch. 2 (observing behaviour, algorithmic confounding); Salganik, Dodds & Watts (2006), MusicLab; Schelling, *Micromotives and Macrobehavior*; Lazer et al. (2020), obstacles and opportunities.
