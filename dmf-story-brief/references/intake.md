# Intake: Where Sparks Come From

Step 2 of `dmf-story-brief`, and the routes the monthly slate in
`writing-topic-generation` reads. This file is the **only home** of the intake
sources, their routes, windows and rules. `writing-topic-generation`'s
`references/slate.md` points here.

A **spark** is one dated item from outside the publication: a comic, a post, a
paper, a chart, a quake, a recall, a found document. It is raw material for a
collision in pitching, and the story takes the idea only.

## What a daily run reads

At most four fetches, in this order:

1. **XKCD.** The newest comic, if it is under ten days old and unspent.
2. **LessWrong.** Up to three posts from the last seven days, ranked by karma
   per day since posting.
3. **The day's wildcard**, from the rotation below.
4. **The next wildcard**, only when the day's wildcard fails or returns nothing
   inside its window.

Reading a candidate post, paper or explainer beyond its listing costs a page;
two pages per run at most. Record each spark in conversation with source, URL,
publication date and a one-sentence paraphrase.

A spark is **spent** when its URL sits in the Spark column of a Runs (v6) row
dated within the last 60 days (`ledger.md`).

## Sources

All routes were fetched on 22 or 24 Nov 2026 and returned items dated within
the week, except where noted. Windows count back from the run's date.

| Source | Kind | Route | Window | Role |
| --- | --- | --- | --- | --- |
| XKCD | Comic | `https://xkcd.com/info.0.json` (newest), `https://xkcd.com/<n>/info.0.json` | 10 days | Daily; Curiosities |
| explain xkcd | Comic helper | `https://www.explainxkcd.com/wiki/index.php/<n>` | With its comic | Read only when the alt text leaves the joke unclear |
| LessWrong agent API | Discourse | `https://www.lesswrong.com/api/home`, `/api/curated`, `/api/latest?limit=<n>` (max 100), `/api/post/<id>?compact=1`, `/api/tag/<slug>` | 7 days daily; 35 days monthly | Daily; Discourse |
| SMBC | Comic | `https://www.smbc-comics.com/comic/rss` | 14 days | Wildcard 1 |
| Hacker News API | Discourse | `https://hacker-news.firebaseio.com/v0/topstories.json`, then `/v0/item/<id>.json` | 3 days | Wildcard 2 |
| NASA APOD | Science, image | `https://science.nasa.gov/apod/` | 3 days | Wildcard 3 |
| Our World in Data | Data | `https://ourworldindata.org/atom-data-insights.xml` | 14 days | Wildcard 4 |
| USGS significant earthquakes | Nature, places | `https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/significant_week.geojson` | 7 days | Wildcard 5; rule 9 |
| The Public Domain Review | History | `https://publicdomainreview.org/rss.xml` | 21 days | Wildcard 6; found documents for the forms |
| Atlas Obscura | Places | `https://www.atlasobscura.com/feeds/latest` | 14 days | Wildcard 7 |
| FDA recalls and safety alerts | Profession | `https://www.fda.gov/about-fda/contact-fda/stay-informed/rss-feeds/recalls/rss.xml` | 14 days | Wildcard 8 |
| Charlie's Tier 0 and 1 feeds | Mixed | One feed per turn, in this order: Import AI, Epoch AI, AI Futures Project, Hyperdimensional, Construction Physics, Bits about Money, Noahpinion, Dan Wang, Shtetl-Optimized, Quanta, Marginal Revolution, Matt Levine. Take the feed link from the site's home page | 14 days | Wildcard 9 |
| Hugging Face Daily Papers | Research | `https://huggingface.co/api/daily_papers` | 7 days | Wildcard 10; monthly Discourse; counts toward the AI share |
| AI Incident Database | Incidents | `https://incidentdatabase.ai/rss.xml` | 30 days | Wildcard 11; monthly Discourse |
| arXiv listings | Science | `https://rss.arxiv.org/rss/<category>`, rotating `astro-ph`, `q-bio`, `physics.hist-ph`, `econ.GN`, `cs.CY` | 7 days | Wildcard 12; monthly Curiosities, non-AI categories first |
| Federal Register API | Law and policy | `https://www.federalregister.gov/api/v1/documents.json?per_page=20&order=newest&conditions[publication_date][gte]=<YYYY-MM-DD>` | 14 days | Wildcard 13; monthly Curiosities and Calendar |

**The wildcard rotation** runs through the thirteen rows marked Wildcard, in
the numbered order, by day of the year: wildcard = (day of year mod 13) + 1.
Each comes round about every thirteen days. The arXiv category and the Tier 0
and 1 feed advance one place each time their turn comes.

**Tested and left out** (each failed on the date shown; a later test may bring
one back, in a release that edits this table): Wikipedia's Main Page (an
October snapshot on 22 Nov), its "on this day" feed and Special:Random (not
found, 24 Nov); UN News RSS (refused under its robots.txt, 24 Nov); the
Metaculus API (client error, most likely a login wall, 24 Nov); the Manifold
Markets API (its popular route returned markets from 2022 and 2023, 24 Nov).

## Rules

1. **Dates first.** Every spark carries a confirmed publication date, and a
   spark outside its window is dropped. LessWrong's `/api/latest` lagged a week
   behind `/api/home` in testing, and the Federal Register returns month-old
   documents unless the query names a start date.
2. **Robots first.** A path a site's robots.txt disallows is never fetched,
   with no workaround. WebFetch enforces this on every request. SMBC's
   robots.txt bars only `/comiccontrol/` (read 24 Nov). The AI Incident
   Database, the Public Domain Review and Atlas Obscura returned errors for
   their robots.txt at release: the first run to use one reads its robots.txt,
   says what it allows, and drops the source for that run if the route is
   barred or the file cannot be read. LessWrong bars `/allPosts` and `/graphiql` and asks for
   three seconds between requests; arXiv bars `/api` on its main host and asks
   for fifteen.
3. **Light touch.** The daily limits above, and the crawl delays between
   requests to the same host.
4. **Paraphrase only.** The brief quotes nothing from a source beyond its
   title, and the story never reproduces a comic, a post, a chart or an
   image. A number from a chart may appear as a fact in the story's own words.
5. **No fiction as a spark.** LessWrong's Fiction tag, SFF magazines and the
   Public Domain Review's literary items are other writers' stories.
6. **Real people stay offstage.** A post's author never becomes a character,
   a spark about one named person's conduct is skipped (a Hacker News thread
   included), and satire of a real lab goes through a fictional stand-in, as
   *Stop The Presses!* did with Anthropocentric.
7. **Fictionalize the accused.** A company named in a recall, an enforcement
   notice or an incident report never appears under its own name as the
   wrongdoer.
8. **Rotation, then fallback.** When a source fails, the next wildcard is
   tried once. A failed or empty fetch never stops a run; with no sparks at
   all, the run pitches from the slate and the cast and says so.
9. **Disasters at a distance.** An earthquake or storm with deaths may supply
   a place or its physics, and its victims stay out of the story. No story is
   set inside such a disaster within 30 days of it.
10. **Count the AI lean.** Hugging Face papers, the AI Incident Database,
    arXiv's computer-science lists and much of Hacker News lean toward AI.
    Their sparks count toward the AI-cluster share the monthly Review reports.
11. **One spark, one source.** A pitch credits its spark to the route it came
    from, and the ledger's Spark column carries the URL, so a dead feed shows
    up as zero sparks in the Review.
12. **No credit on the post.** Sparks supply ideas only; the post body's rule
    is in `dmf-substack-publish`'s `references/house-style.md`.

## Taking from LessWrong

The routes do not state their order, so sort locally. Keep posts inside the
window, compute karma per day since posting, and take the top three that pass
rules 5 and 6. Takeoff posts are eligible and may lead to a `foom` keyword. For
the monthly Discourse method (themes across 35 days) see
`writing-topic-generation`'s `references/slate.md`.

## When this file changes

A new source, a changed route or window, or a retired source is a
`dmf-story-brief` release. Check `writing-topic-generation`'s `slate.md`,
which names the sources each lane reads.
