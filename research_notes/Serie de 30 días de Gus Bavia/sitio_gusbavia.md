# gusbavia.com as a source for the 30-day HTML dashboard series (30 packs in 30 days)

Method (30 Nov 2026): fetched https://gusbavia.com (it 301-redirects to https://www.gusbavia.com/), robots.txt and sitemap.xml. The site is a client-side React SPA (Vite build, Lovable-style hosting behind Cloudflare). Every path returns the same 2,269-byte HTML shell, so I downloaded the main JS bundle (`/assets/index-gKkbhfwf.js`, about 1 MB) and all 11 lazy-loaded chunks (About, CommunityResources, ConnectSection, DesignPhilosophy, FavikonRankings, FieldNotes, LatestNews, LinkedInPosts, PowerBIUpdates, etc.). All page text (English and Portuguese i18n strings), routes and outbound links are inside those files, so I searched them directly. No login, paywall or bot protection was bypassed. Members-only items are recorded only by title.

## Does gusbavia.com have a page, blog or gallery for the 30 packs? Which days are listed?

### Takeaway
No. The live deployment of gusbavia.com has nothing about the 30-day HTML dashboard series: no "/30", "packs", "01/30", "30 days" or "#30PacksIn30Days" text, and no solar farm, leave planner, month-end close, freight, builder or spend-map content. The newest dated item in the build is from 6 July 2026, so the deployment is older than the series (started around November 2026). The site cannot be used to build the authoritative day list. That list still has to come from LinkedIn.

### Cited Findings
- The sitemap lists only two URLs: `/` and `/layouts`. robots.txt allows all crawlers and adds nothing else. — [sitemap.xml](https://gusbavia.com/sitemap.xml); [robots.txt](https://gusbavia.com/robots.txt)
- Routes in the client bundle: `/`, `/layouts`, `/resources`, `/showcase`, `/showcase/world-of-peaches-ep02`, `/showcase/world-of-peaches-ep03`, `/showcase/series-ep02-coming-soon`, `/showcase/series-ep03-coming-soon`, `/account`, `/auth`, `/privacy`, `/terms`, `/unsubscribe`, `/iceberg`, `/vector`. None is a 30-day or packs page. Requests to /packs, /30, /30packs, /blog, /series, /html and /members all return the same SPA shell with HTTP 200, which is the SPA fallback and not real pages. — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)
- Searching every downloaded JS file found zero matches for "solar", "Melbourne", "bookkeep", "freight", "Outfit", "three.js" or "30 Packs". The only "30 days" match is in the privacy policy, about data deletion. — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)
- The latest dated content is the "Latest News" list of Microsoft Power BI blog items, which ends on 30 June to 6 July 2026 (Desktop Bridge preview, Gartner MQ 2026, Visual Calculations GA, Tooltip options GA). The latest "Field Note" is dated 07 May 2026. — [LatestNews chunk](https://www.gusbavia.com/assets/LatestNews-DCD6XUIU.js); [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)
- The only serialized content on the site is a different series, "The Peaches Playbook" / "Behind the Dashboards" campaign (6 episodes, "new drop every Wednesday", April–May 2026), about how he built his championship dashboard "The World of Peaches". The episode titles are: 01 "Data first. Pixels later."; 02 "The execution. Foundation to product."; 03 "The wireframe asked. The model answered." (members-only); 04 "The visible build. Composition and navigation."; 05 "Trade. Who exports, who imports."; 06 "Tabular view. Build your own lens." Episode 4 onward is marked "Coming soon" in the build. — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)
- The site's self-description: "Power BI Dataviz World Champion 2026", "Front-End Analytics Engineer", Sydney (GMT+11), "Head of Data Visualisation", originally from Londrina, Brazil, 10+ years in data and analytics. He won the live final at FabCon Atlanta, 18 March 2026. — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)

### Inferences
- The series probably runs only on LinkedIn, at least up to this deployment. If Gus later adds a gallery, it would likely go under `/showcase` (the existing "Campaign Series" gallery that pairs each LinkedIn post with a deeper on-site write-up) or `/resources`. Neither has anything about the series today.
- The earlier research's "already known" facts (01/30 solar farm with three.js, SVG, CSS glass, Outfit font and 2D fallback; 04/30 spend brief; 05/30 Melbourne leave planner; 07/30 Sydney bookkeeping month-end close; 08/30 ambiguity; the unplaced freight, builder site desk, timber apartment building and household spend map packs) could be neither confirmed nor corrected from gusbavia.com.

### Gaps
- No authoritative day-by-day list (number, date, title, user, design idea, stack, URL) could be built from the site. This remains open.
- I could not see the site's deploy date in the response headers (no Last-Modified header). The "deployment is older than the series" conclusion rests on the newest content date (6 July 2026).
- Logged-in member areas (`/account`, the members part of `/resources`) were not accessed. The build's member-space labels mention only "Campaign Series" and "Resources", not packs.

## Is anything downloadable or free (HTML source, Power BI rebuild, templates)? Is anything members-only?

### Takeaway
The site offers free and open-source material, but nothing tied to the 30-day series. "Custom HTML Visuals" appears only as a future "Also coming" drop, next to "PBIX Templates" and "DAX Patterns". That matches the HTML-first direction of the series, but there is no download yet.

### Cited Findings
- The Members "Resources" area calls itself "Free, open-source material from the GUSBAVIA studio. Each drop comes out of a real build: tested first, published after." Live drops:
  - "Fabric Apps Skills" (Bootstrap, Lakehouse Live, Write-back): Claude Code agent skills, on [github.com/gusbavia/fabric-apps-skills](https://github.com/gusbavia/fabric-apps-skills)
  - "Power BI Skills": PBI Lifecycle v0.3.3, PBI Project Hub v1.0.0 (Obsidian vault), and a theme skill, on [github.com/gusbavia/pbi-lifecycle](https://github.com/gusbavia/pbi-lifecycle), [pbi-project-hub](https://github.com/gusbavia/pbi-project-hub) and [pbi-theme](https://github.com/gusbavia/pbi-theme)
  - The install path given is `~/.claude/skills/`.
  
  — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)
- "Also coming" items: "PBIX Templates", "DAX Patterns", "Custom HTML Visuals". The community blurb says: "Reusable PBIX files, DAX patterns and custom HTML visuals are next." — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)
- Other free items:
  - "Dashboard Layout Templates" at `/layouts`: an SVG wireframe export tool, "Free Tool · Viz Culture". It is labelled "Members only — Sign in… it stays free".
  - "The UX Playbook for Data Teams": 12 pages, free PDF.
  - "From Dashboards to Decisions: Playbook": labelled "Members-only playbook — Sign in (it's free)".
  
  — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)
- Membership is a free account ("Create a free account"), not a paid tier. — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)

### Inferences
- If a 30-pack download appears later, it will most likely be released as the "Custom HTML Visuals" drop in Resources, behind a free sign-in. This is speculation, based only on the roadmap label.

### Gaps
- Not verified whether any 30-day HTML source files or Power BI rebuilds are published anywhere: on the site, on his GitHub, or as LinkedIn attachments. The GitHub API and the profile page were blocked from this session (HTTP 403), so I could not list his repositories or check for a series repo.

## How does Gus frame the series (purpose, rules, the "AI sketches the HTML, then build in Power BI" workflow)? Any linked LinkedIn post URLs?

### Takeaway
The site says nothing about the 30-day series' framing. It does document related positions that fit the series: an AI-assisted build workflow (Claude Code agent skills), "HTML Visuals" as a skill and upcoming resource, and a design process of "data first, pixels later" plus "wireframe → data mapping". The LinkedIn post URLs embedded on the site are all from January–February 2026, before the series, so they are not series posts.

### Cited Findings
- LinkedIn posts embedded on the site (in the "Insights & Posts" carousel), all from the championship and healthcare-dashboard period of January–February 2026. None is from the 30-day series:
  - [gusbavia_datavisualization-dataviz-dashboarddesign-activity-7415974428670398466-rdHn](https://www.linkedin.com/posts/gusbavia_datavisualization-dataviz-dashboarddesign-activity-7415974428670398466-rdHn)
  - [gusbavia_datavisualization-dataviz-dashboarddesign-activity-7418807741785223168-ZlhT](https://www.linkedin.com/posts/gusbavia_datavisualization-dataviz-dashboarddesign-activity-7418807741785223168-ZlhT)
  - [gusbavia_datavisualisation-storytellingwithdata-analyticsdesign-activity-7420970177456160768-eVTY](https://www.linkedin.com/posts/gusbavia_datavisualisation-storytellingwithdata-analyticsdesign-activity-7420970177456160768-eVTY)
  - [gusbavia_powerbi-healthcareanalytics-dashboarddesign-activity-7428935472334155776-2JIL](https://www.linkedin.com/posts/gusbavia_powerbi-healthcareanalytics-dashboarddesign-activity-7428935472334155776-2JIL)
  - [gusbavia_powerbi-healthcareanalytics-dashboarddesign-activity-7429472494862118915-fRh6](https://www.linkedin.com/posts/gusbavia_powerbi-healthcareanalytics-dashboarddesign-activity-7429472494862118915-fRh6)
  
  The site's titles for them are "What Do You Think of This Design?", "Entering the World Championship", "Round 2 Might Surprise You", "Same Structure, Different System" and "Dashboards Are About Decisions". — [LinkedInPosts chunk](https://www.gusbavia.com/assets/LinkedInPosts-DXCC_TR4.js)
- The About section lists "HTML Visuals" as a skill tag next to "DAX Patterns". — [About chunk](https://www.gusbavia.com/assets/About-o01oCxa3.js)
- His process in Peaches Playbook Episode 01:
  - "Four things happen before Power BI even opens": raw data audit, a narrative doc ("the brief in markdown"), design decisions "made once, up front, reused consistently", and "Wireframe → data mapping. No chart without its data… Quick layout sketch. Then every visual on that sketch is tied back to its source fields and measures."
  
  This is the closest thing on the site to a "sketch first, then build in Power BI" method, but it is not the AI/HTML version described for the 30-day series. — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)
- Field Notes that state his design principles:
  - "A dashboard is not a reporting surface. It is a decision interface." (02 Mar 2026)
  - "The model is the report before the report exists." (07 May 2026)
  - "Users do not struggle with numbers. They struggle with hierarchy." (21 Feb 2024)
  
  — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)
- The Fabric Apps Skills intro shows AI-assisted building. He says he "spent a weekend building a complete team dashboard as a native Fabric App" with an AI coding assistant (Claude Code) and packaged the lessons as skills. — [gusbavia.com bundle](https://www.gusbavia.com/assets/index-gKkbhfwf.js)

### Inferences
- The "AI sketches the HTML, then build in Power BI" framing fits patterns that predate the series and appear on the site: his "wireframe → data mapping" gate, his use of Claude Code skills, and "Custom HTML Visuals" on his roadmap. The site does not state that framing for the 30-day series itself, so any wording of the series' purpose or rules must come from his LinkedIn posts.

### Gaps
- No 30-day series LinkedIn post URLs (`linkedin.com/posts/gusbavia_…` from November 2026) were found on gusbavia.com, so there were none to fetch.
- I did not fetch the five embedded January–February 2026 posts, because they fall outside the series.
- The series' stated purpose and rules, the per-pack details (user, design decisions, stack), the dates, and whether 08/30 was a comparison post or a freight planner all remain unverified from Gus's own site.
