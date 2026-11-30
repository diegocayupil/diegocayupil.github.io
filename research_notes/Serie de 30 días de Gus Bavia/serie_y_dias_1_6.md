# Gus Bavia's 30-day LinkedIn series: the series itself and Days 1–6

> Research date: 2026-11-30. **Access limits (important for the report writer):**
> - `www.linkedin.com/in/gusbavia` (and the reposters' profiles `olamilekan-ridwan`, `cyfernando`) answer with HTTP **999** plus a JS redirect to `/authwall`. Without login, curl gets no posts or activity. I did not try to get around the authwall.
> - `www.gusbavia.com` is **blocked by the network policy**: the proxy returns CONNECT 403.
> - `au.linkedin.com` and `www.linkedin.com` cannot be reached via WebFetch (DNS not allowed). Only curl reaches www.linkedin.com, and it lands on the authwall.
> - The GitHub API `users/gusbavia/repos` is blocked for this session (403 "sessions are bound to their configured repositories"). github.com HTML also returns 403. `git ls-remote` works for public repos.
> - Web search (about 10 queries in English plus combined EN/ES/PT terms) **did not index any individual post from the series**, so I did **not get any linkedin.com/posts/gusbavia_... or /feed/update/... URL**.
> All information about the series comes from search-engine snippets of LinkedIn profiles, not from pages I fetched directly. Treat it as medium-low confidence.

## 1. What is the series called, and how was it announced (kickoff post)?

### Takeaway
The only evidence I found describes it as a **"30-day HTML dashboard series"**: each day an HTML/front-end dashboard (not native Power BI). It **opened (Day 1) with a solar farm dashboard**. I could not find an official name, a hashtag, an exact start date or the kickoff post. One search summary called it **"30 packs in 30 days"**, which suggests each day ships a downloadable "pack", but no other source confirms that wording.

### Cited Findings
- A post reshared on Olamilekan Ridwan's LinkedIn profile says that "Gus Bavia's 30-day HTML dashboard series opened with a solar farm dashboard". Ridwan **rebuilt it in Power BI with Claude Code** and credits Bavia for the original design. — [Olamilekan Ridwan, LinkedIn (search snippet)](https://www.linkedin.com/in/olamilekan-ridwan/)
- A second version of the same post, on Cyril Fernando's profile, adds that Claude Code wrote two custom TypeScript visuals for the Power BI rebuild: a site map and a time scrubber that filters the whole report. The method: save as .pbip, so the report becomes JSON (PBIR) and the model becomes text (TMDL). — [Cyril Fernando, LinkedIn (search snippet)](https://www.linkedin.com/in/cyfernando/)
- In the Ridwan rebuild, DAX measures return SVG, the Image visual renders it, and the cards still respond to filters. — [Olamilekan Ridwan, LinkedIn (search snippet)](https://www.linkedin.com/in/olamilekan-ridwan/)
- A search summary of Gus Bavia's profile mentions a **numbered "30 packs in 30 days" series**, with one item being "a solar-farm dashboard built with three.js". — [Gus Bavia, LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/). *Not confirmed by a second source. The phrase may come from the search engine's own summary.*
- **Stated framing (Gus's position on HTML vs Power BI)**, attributed to a post of his in the same snippet: Power BI wins on speed, skill barrier, data infrastructure and sharing. HTML wins on one thing, **design freedom, pixel by pixel**. His recommendation: **ask AI to sketch the HTML first, then build the real thing in Power BI.** — [Gus Bavia, LinkedIn (search snippet)](https://www.linkedin.com/in/gusbavia/)
- Context: Gus Bavia won the 2026 Power BI DataViz World Championship with "The World of Peaches" (FabCon Atlanta). — [Fabric Community](https://community.fabric.microsoft.com/t5/Contests-Gallery/The-world-of-peaches-by-Gus-Bavia/m-p/5135424); [GitHub the-world-of-peaches](https://github.com/gusbavia/the-world-of-peaches)

### Inferences
- The series' format looks like this: **one HTML/CSS/JS dashboard per day** (with three.js, SVG and CSS glass), shown as a design reference, so the community can rebuild it in Power BI (with HTML-from-DAX/SVG or custom visuals). The "packs" wording, if correct, suggests each day ships downloadable files.
- The promise of the 30 days appears to be to show design freedom in HTML and then encourage translating it to Power BI (the "AI sketches the HTML first, then build in Power BI" workflow). This is consistent with his public repos (pbi-theme, pbi-report-generator, HTML components from DAX).

### Gaps
- Official name, hashtag, start date and kickoff post URL: **not found**. If it is "currently around day 12" on 2026-11-30, the estimated start is ~2026-11-19 (pure inference, unverified).
- I found no GitHub repo tied to the series. These guessed names do not exist or are not public (git ls-remote asks for credentials): `30-packs`, `30-packs-in-30-days`, `30packs`, `packs`, `pbi-packs`, `30-days`, `30-day-packs`, `pbi-30-packs`, `solar-farm`, `pbi-solar-farm`, `threejs-powerbi`, `pbi-threejs`. I could not list the full repo set: the API and the HTML page are blocked.

## 2. What does each of Days 1–6 teach about his dashboard design style?

### Takeaway
I could document only **Day 1 (solar farm dashboard)**, from search snippets. **Days 2–6: not found.**

### Cited Findings
**Day 1: Solar farm dashboard** (date not found; post URL not found)
- An isometric 3D model of the solar farm, with a **single time scrubber** that replays the whole day. — [Olamilekan Ridwan, LinkedIn (snippet)](https://www.linkedin.com/in/olamilekan-ridwan/)
- Front-end stack as Gus describes it in his post: **three.js with real shadows, SVG charts, CSS glass (glassmorphism), Outfit font, and a 2D fallback if 3D can't load.** — [Gus Bavia, LinkedIn (snippet)](https://www.linkedin.com/in/gusbavia/). *The search engine says the snippet is "probably" about the solar dashboard but doesn't say so outright.*
- Attached file/repo: not found. "Pack" suggests downloadable files, unconfirmed.
- How others translated it to Power BI: DAX returning SVG in the Image visual; two TypeScript custom visuals (site map and time scrubber as a cross-filter); PBIP/PBIR/TMDL edited as text by Claude Code. — [Ridwan](https://www.linkedin.com/in/olamilekan-ridwan/); [Fernando](https://www.linkedin.com/in/cyfernando/)

**Day 2:** not found.
**Day 3:** not found.
**Day 4:** not found.
**Day 5:** not found.
**Day 6:** not found.

Searches tried without results for days 2–6: "Gus Bavia 30 days Power BI LinkedIn"; "gusbavia "Day 1" dashboard"; "Gus Bavia "day 1" OR "day 2" OR "day 3" Power BI series linkedin"; "Gus Bavia challenge 30 days dashboard design November 2026"; "linkedin.com/posts/gusbavia"; "Gus Bavia "30 days" OR "30 dias" OR "30 días" Power BI"; ""30 packs in 30 days" Gus Bavia"; ""Gus Bavia" "Pack 1"…"; "Gus Bavia three.js Power BI HTML visual solar"; "Gus Bavia "HTML dashboard" 30-day series…"; "Olamilekan Ridwan Gus Bavia solar dashboard…". The search engine only returned his profile, his GitHub repos (pbi-theme, pbi-report-generator, pbi-project-hub, the-world-of-peaches, city-sustainability-scorecard) and unrelated pages.

### Inferences
- Day 1 already sets out style traits: a cinematic/immersive "hero" (3D scene), **time as the main interaction** (day scrubber), a dark/glass aesthetic (CSS glass), a geometric sans typeface (**Outfit**), lightweight SVG charts, and **graceful degradation** (2D fallback). These traits match his earlier public work (welcome screens and HTML components from DAX).

### Gaps
- Dates, titles, specs (colors, sizes) and URLs for days 1–6. Getting them requires access to the LinkedIn feed with login, or to gusbavia.com (blocked). Suggestion for the user: open `linkedin.com/in/gusbavia/recent-activity/all/` with their own session and copy the URLs of the first 6 posts. The public post pages (`linkedin.com/posts/gusbavia_...`) do expose og:description and could then be read with curl.

## 3. Which public URLs exist for each post?

### Takeaway
**I found no post URLs** for the series (neither `/posts/gusbavia_...` nor `/feed/update/urn:li:activity:...`). The only reachable references are profile pages (authwall) with search snippets.

### Cited Findings
- Gus's profile: https://www.linkedin.com/in/gusbavia/ (authwall, HTTP 999 via curl) — [LinkedIn](https://www.linkedin.com/in/gusbavia/)
- Profiles that reshared or rebuilt Day 1: https://www.linkedin.com/in/olamilekan-ridwan/ and https://www.linkedin.com/in/cyfernando/ (authwall) — [Ridwan](https://www.linkedin.com/in/olamilekan-ridwan/); [Fernando](https://www.linkedin.com/in/cyfernando/)
- A related community repo applying the "Gus Bavia method" (a payroll dashboard brief): https://github.com/PatricRc/Claude-Demo-Powerbi/pull/1 — not verified as part of the series. — [GitHub PR](https://github.com/PatricRc/Claude-Demo-Powerbi/pull/1)

### Inferences
- Without post URLs, the report writer should present Days 2–6 as "not documented" and Day 1 as "partially documented from snippets".

### Gaps
- Other days found (7+): **none** found incidentally.
- Blocked hosts: gusbavia.com (proxy 403), au.linkedin.com (DNS not allowed), the GitHub user API (403 by session policy), the github.com HTML profile (403). LinkedIn profiles: authwall (999), which I did not try to get around.
