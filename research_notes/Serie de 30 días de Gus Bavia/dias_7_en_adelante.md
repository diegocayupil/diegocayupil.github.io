# Serie de 30 días de Gus Bavia: día 7 en adelante

Research date: 2026-11-30. Scope: posts numbered 07/30 onward in Gus Bavia's 2026 LinkedIn series.

**Method and access limits (read first)**
- `www.linkedin.com` via curl: the profile page returned HTTP 429, then a JS challenge page (meta-refresh to linkedin.com). `/in/gusbavia/recent-activity/all/` returned HTTP 999 (LinkedIn bot protection). I stopped there and did not try to get around it. I never had an individual post URL, so I could not test the og:description route on a post page.
- `au.linkedin.com` and `gusbavia.com` / `www.gusbavia.com`: blocked by the session's egress proxy (CONNECT 403). WebFetch to `www.linkedin.com` also failed (ENOTFOUND, which means not allowed for the WebFetch tool).
- GitHub user-level API (`/users/gusbavia/repos`) is refused in this session ("sessions are bound to their configured repositories"). I could not list his repos, so I could not check whether any repo goes with the series.
- Everything below comes from web-search snippets of the indexed LinkedIn profile page (https://www.linkedin.com/in/gusbavia/). The search tool paraphrases those snippets, and in places they contradict each other. Treat the details as unverified until someone reads the actual posts.

## Which days from 7 onward have been published, and what does each teach?

### Takeaway
The indexed sources show the series only through **08/30**, with dates around 9–16 Nov 2026. I found no evidence for 09/30–12/30. If those exist, they were not indexed or reachable. The series is branded as dashboard "packs" (hashtag reported as #30PacksIn30Days; posts numbered "(NN/30)"). It is a *30-day HTML dashboard series* with front ends "coded with AI agents", not a Power BI design tutorial series. Day 7 is a month-end close screen. Day 8 is either a freight load planner or an "HTML vs Power BI" post; the sources conflict.

### Cited Findings
- The series is the "30-day HTML Dashboard series". It opened (Day 1) with a solar farm dashboard: an isometric 3D farm model, with a time scrubber that replays the whole day. — [Olamilekan Ridwan repost (LinkedIn profile, search snippet)](https://www.linkedin.com/in/olamilekan-ridwan/); also shared by [Cyril Fernando](https://www.linkedin.com/in/cyfernando/)
- Posts on Gus's profile are numbered "(01/30)" through "(08/30)", with dates of roughly 9–16 Nov 2026 (the snippets give only relative timestamps, which are not in consistent order). No entry past 08/30 appeared. — [Gus Bavia LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/)
- The series is tagged **#30PacksIn30Days**, and each post presents a "pack". — [Gus Bavia LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/). A direct search for that hashtag returned nothing, so the tag name is unconfirmed.
- **Day 07/30, month-end close screen:** the opening line is "Month-end close is a pile of exceptions." The pack is "a close screen for a Sydney team keeping the books for six clients", and the audience is a finance ops lead on close day 5 of 8. The front end was built with AI agents. It was about 21 days old at search time, which puts it around 9 Nov 2026. — [Gus Bavia LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/)
- **Day 08/30, conflicting reports:**
  - (a) One search summary says the profile has a post marked "Day 8 of 30" comparing HTML and Power BI. In that post Power BI wins on speed, skill barrier, data infrastructure and sharing, HTML wins on "design freedom, pixel by pixel", and the suggested workflow is to have AI sketch the HTML first, then build the real thing in Power BI. The same snippet set says the front end was "built with AI agents, curated with a UI/UX eye, using three.js, SVG charts, and CSS glass effects". — [Gus Bavia LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/)
  - (b) Another search summary lists the 02–08 topics as: leave planner (Melbourne tech team), site desk (Sydney builder), load planner (port rail terminal), close screen (accounting team), progress screen (timber apartment building), household spend map, and "a load planner for an overnight Sydney to Melbourne run". That last one may be 08/30. — [Gus Bavia LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/)
  - The freight load planner text: "Every wagon on a freight train has two quiet limits: deck length, and the weight the line can carry." It checks each wagon against both limits before a box is loaded and has a hover preview of the stack, a yard dwell view and a departures board. Front end coded with AI agents. A later post points to a members area on gusbavia.com for a report breakdown. — [Gus Bavia LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/)
- **Days 09/30 – 12/30: not found.** Queries tried: "Day 10 of 30" / "Day 11 of 30" / "Day 12 of 30" / "Day 9 of 30" with his name; "(09/30)"–"(12/30)" with "pack"; "gusbavia 07/30…12/30"; "#30PacksIn30Days"; "linkedin.com/posts/gusbavia"; "Gus Bavia of 30 HTML dashboard November 2026". None returned a post numbered above 08/30.

### Inferences
- If Day 1 was around 9 Nov and the series posts daily, today (30 Nov) would be about day 21–22, not day 12. The "around day 12" figure from the brief therefore suggests either a slower cadence or a later start. The search snapshot only reaches 08/30, so I cannot pin down the real latest day number.
- The series is aimed at HTML front-end dashboard design, with Power BI as the comparison or rebuild target, not at Power BI DAX techniques. Each post seems to follow a fixed structure: a domain hook line, then a named user and context (city, team, role, timing), then what the screen does, then a stack note (AI agents, CSS grid, inline SVG, three.js, glass effects).
- The two conflicting day-8 descriptions could both be true: one post could cover the load planner and also discuss HTML vs Power BI. That is not confirmed.

### Gaps
- Exact dates, post URLs (linkedin.com/posts/… or feed/update/urn), engagement counts and the full text for 07/30 and 08/30. Blocked by LinkedIn 429/999 and the lack of indexed post URLs.
- Whether days 09–12 or later exist, and what they cover. Not indexed, and the profile could not be read.
- Concrete specs (hex colors, font sizes, DAX/HTML/SVG code) for any day from 7 on. None appeared in the snippets.
- Whether templates or files are attached. The only lead is the "members area at gusbavia.com", and gusbavia.com is blocked by the network policy.

## What public URLs exist for each post?

### Takeaway
I did not find a single individual post URL for day 7 onward. The only stable URL is the profile, which is the page the search engine indexed the post text from.

### Cited Findings
- Profile (holds the indexed post text): https://www.linkedin.com/in/gusbavia/ — [source](https://www.linkedin.com/in/gusbavia/)
- Third-party reposts of Day 1 (solar farm rebuilt in Power BI with Claude Code, including custom TypeScript visuals such as a time scrubber): [Olamilekan Ridwan](https://www.linkedin.com/in/olamilekan-ridwan/), [Cyril Fernando](https://www.linkedin.com/in/cyfernando/)
- Related non-series resources: [the-world-of-peaches repo](https://github.com/gusbavia/the-world-of-peaches) (winning report from the 2026 World Championship, with PBIX, TMDL, 45 DAX measures and 17 HTML/CSS components); [city-sustainability-scorecard repo](https://github.com/gusbavia/city-sustainability-scorecard) (Round I entry: 223 measures, 74 HTML components); [pbi-project-hub README](https://github.com/gusbavia/pbi-project-hub/blob/main/README.md); [pbi-theme SKILL.md](https://github.com/gusbavia/pbi-theme/blob/main/SKILL.md); [Fabric community winner post](https://community.fabric.microsoft.com/t5/Contests-Gallery/World-Champion-Winner-The-world-of-peaches-by-Gus-Bavia/m-p/5135424)

### Inferences
- With linkedin.com reachable but rate-limited, a later retry of the profile, or of a known `linkedin.com/posts/gusbavia_...` URL if one turns up, could yield og:description text.

### Gaps
- Post URLs for every day. lnkd.in short links were never found to try.

## Are there recurring formats?

### Takeaway
Every post I could see shares one format: a numbered "(NN/30)" pack, a one-line domain hook, a specific persona and place (mostly Australian), a description of an interactive HTML dashboard, and a note that the front end was coded with AI agents. I found no evidence of carousels, before/after posts or template downloads. One post points to a members area on gusbavia.com.

### Cited Findings
- Persona and place framing: "Sydney team keeping the books for six clients … finance ops lead on close day 5 of 8" (07/30); a Melbourne tech team leave planner (05/30); a port rail terminal yard planner; a Sydney builder site desk. — [Gus Bavia LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/)
- Stack notes: CSS grid, pointer-driven bars and inline SVG charts (leave planner, 05/30); three.js, SVG charts and CSS glass effects; "front end coded with AI agents". — [Gus Bavia LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/)
- Brief-writing lesson (04/30): "Why did this month feel expensive?" makes a better brief than "show spend by category". — [Gus Bavia LinkedIn profile (search snippet)](https://www.linkedin.com/in/gusbavia/)

### Inferences
- Community members rebuild the HTML packs in Power BI, for example the Day 1 rebuild with Claude Code. That fits Gus's stated workflow: sketch the HTML first, then build in Power BI.

### Gaps
- Media format (video, carousel, image) and engagement numbers could not be seen.

**Other days found (for the days 1–6 researcher):**
- 01/30: solar farm, isometric 3D model with a day-replay scrubber. Hook: "A solar farm can lose a good share of a sunny day and nobody notices until the monthly report." — [profile snippet](https://www.linkedin.com/in/gusbavia/); [Ridwan repost](https://www.linkedin.com/in/olamilekan-ridwan/)
- 04/30: spend-analysis brief ("Why did this month feel expensive?"), possibly the household spend map. — [profile snippet](https://www.linkedin.com/in/gusbavia/)
- 05/30: leave planner for a small Melbourne tech team. One row per person, a cover score under each day, CSS grid, pointer-driven bars, inline SVG. — [profile snippet](https://www.linkedin.com/in/gusbavia/)
- 02–06 (exact numbers not mapped): freight train load limits / port rail terminal load planner, Sydney builder site desk, timber apartment building progress screen ("live tower"?), household spend map. — [profile snippet](https://www.linkedin.com/in/gusbavia/)
