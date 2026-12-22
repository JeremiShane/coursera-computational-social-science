# YouTube featured and recommended videos scraper (Web Scraper extension)

A working setup for scraping a YouTube channel's featured videos and the recommended videos shown beside each one, using the free [Web Scraper](https://webscraper.io/) Chrome extension. Built and run on 21 Dec 2026. The course PDFs were written for an older version of both YouTube and the extension; this guide records what works now.

Background and caveats: [web scraping and platform data](../../notes/topics/web-scraping-platform-data.md).

## Result

| Column | Meaning |
|---|---|
| `featured` | Link to a video on the channel's Videos page |
| `featured_title` | That video's title, read from its own page |
| `recommended` | Title of one video in its recommendation sidebar |
| `recommended_link` | Link to that recommended video |

Plus Web Scraper's own `web-scraper-order` and `web-scraper-start-url`. One row per featured–recommended pair: about 30 featured × about 20 recommended ≈ 600 rows (National Geographic gave 599).

## 1. Prepare a clean browser

- Make a separate Chrome profile with **Add new profile → Continue without an account**. Don't use a Guest window: it can't run extensions. Don't sign out of your main profile, which turns off sync.
- Check YouTube shows **Sign in** at the top right.
- Turn off ad blockers, including system-wide ones (NordVPN's Threat Protection blocks ads for the whole computer, not just one browser).
- Decide on location: VPN off, or on a chosen server. YouTube shows different recommendations by country. Record which one you used.

## 2. Install the extension

From the Chrome Web Store: **"Web Scraper – Free Web Scraping"** by **webscraper.io**. Watch for look-alikes, and for typos: webscraping.io is an unrelated parked domain. Pin the spider-web icon.

## 3. Open the builder

The extension now has two modes. Use **Advanced**, not the AI Wizard:

- Click the toolbar icon → **Advanced** tab in the side panel, or
- **⌘ + Option + I** (Windows: Ctrl + Shift + I) → **Web Scraper** tab in Developer Tools (click **»** if hidden). Importing sitemaps is done from here, not the side panel.

## 4. Build the sitemap

Start URL: the channel's Videos page, e.g. `https://www.youtube.com/@NatGeo/videos`. Old `/user/...` addresses redirect.

| Where | Type | Id | Selector |
|---|---|---|---|
| `_root` | Link, Multiple | `featured` | `a.ytLockupMetadataViewModelTitle` |
| inside `featured` | Text | `featured_title` | `h1 yt-formatted-string.ytd-watch-metadata` |
| inside `featured` | Element (scroll), Multiple on, Scroll off | `rec` | `div#secondary.ytd-watch-flexy yt-lockup-view-model` |
| inside `rec` | Text | `recommended` | `a.ytLockupMetadataViewModelTitle` |
| inside `rec` | Link, Multiple off | `recommended_link` | `a.ytLockupMetadataViewModelTitle` |

To build selectors inside `featured`, open any video from the channel (pause it), then click **0 >** next to `featured` to go one level down.

The same tree as an importable file: [`youtube_sitemap.json`](youtube_sitemap.json). It was reconstructed from the selectors above rather than exported from the extension, so check the previews after importing. Change `_id` and `startUrl` for each channel.

### Why the `rec` container

In the current extension, a Link selector with nothing inside it returns only the URL, so titles need their own Text selector. But two Multiple selectors side by side aren't paired by position. Wrapping each sidebar card in an Element selector, with the title and link inside it, keeps every title on the same row as its own link.

The extension's menu has no plain "Element" type any more. **Element (scroll)** is the container type; untick Scroll.

## 5. Check before scraping

- At `_root`, **Data preview** should show about 30 links. Only the three columns `featured`, `_followSelectorId`, `_follow` appear here; that's normal.
- At `_root / featured`, on an open video, **Data preview** should show that video's title plus 20–40 recommended titles and links. A preview reads the page open in the browser, not every featured video.

## 6. Scrape and export

- **Scrape** with request interval 3000 ms and page load delay 5000 ms. The sidebar loads slowly.
- Leave the pop-up window alone (don't minimize it). About 31 pages, roughly five minutes.
- Refresh the data view, export as CSV, and name it with channel and date, e.g. `natgeo_2026-12-21.csv`. Record date, time and VPN setting.

## Troubleshooting

| Problem | Fix |
|---|---|
| No "Create new sitemap" | You're in the AI Wizard; switch to **Advanced** |
| Clicking selects the thumbnail overlay (`.ytSpecTouchFeedback…`) or the whole sidebar (`div#secondary`) | Type the selector instead of clicking; don't press **Select** afterwards, it overwrites what you typed |
| First sidebar card won't match the others | Start from the second card, or hold Shift |
| Preview shows one record | Multiple is off, or the container has no fields inside it yet |
| Many blank recommendations | Raise the page load delay; Shorts and members-only videos may legitimately have none |
| Channel has no Videos tab | Use the Home page as start URL; videos are in sideways rows, scroll to load all of them first |

## Optional: view counts

The course's extra tutorial also collects views. Add a Text selector `featured_views` inside `featured` (the "47K views" under the title) and `recommended_views` inside `rec` (only the number in the card). Regex to keep the number: `[0-9.,]+[KMB]?`. Make sure it never picks up the time ("3h ago"). Live streams show other text instead of views.

## Next step: Python

For repeated collection, see the [YouTube recommendation networks project](../../projects/youtube-recommendation-networks.md): YouTube Data API for titles, channels and views; Playwright for the sidebar, which the API no longer provides.
