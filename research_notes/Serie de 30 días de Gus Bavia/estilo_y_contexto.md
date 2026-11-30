# Gus Bavia: public teaching on Power BI dashboard design in 2026 (context for the 30-day series)

Research date: 2026-11-30. Access notes: www.gusbavia.com, au.linkedin.com, medium.com and www.datacamp.com are **not reachable** from this session (DNS blocked by network policy; curl to gusbavia.com got proxy 403). www.linkedin.com answered 429 and then a reCAPTCHA "Checking your browser" page, so it was not pursued further. community.fabric.microsoft.com was not fetched (Cloudflare). Wherever a claim below depends only on a search-engine snippet or summary of a page I could not open, it is marked **[snippet only]**. The primary sources actually read are Gus's four public GitHub repos (cloned: the-world-of-peaches, city-sustainability-scorecard, pbi-theme, pbi-project-hub).

## How does Gus describe his design process and principles in his own words?

### Takeaway
His public method, stated the same way in both championship repos: design the dashboard before opening Power BI. Keep design tokens in one source of truth (CSS plus theme JSON). Build bespoke components as HTML/CSS templates fed by DAX, and use native visuals for the charts. Let field parameters drive interactivity instead of "bookmark sprawl". Give every visual an alt-text measure. Make the data model "answer the wireframe".

### Cited Findings
- "The dashboard was designed before Power BI opened. Design tokens live twice, once in CSS and once in the theme JSON, so every component and every native visual reads from the same source of truth. Components were built and refined in isolation, then fitted to their containers. The model answers the wireframe: calendar as a relationship, folders as questions, field parameters driving the dynamic layer instead of bookmark sprawl." — [the-world-of-peaches README](https://github.com/gusbavia/the-world-of-peaches)
- "The report was designed before Power BI opened. It mixes native Power BI visuals for the charts with HTML components rendered from DAX for the cards, panels and headers, so the bespoke pieces are authored like front end templates and fed dynamic values from the model. Metrics are normalised to a common scale before they are composited, so a single livability score stays honest across very different units. Field parameters drive the dynamic layer instead of bookmark sprawl, and every visual carries an alt text measure for accessibility." — [city-sustainability-scorecard README](https://github.com/gusbavia/city-sustainability-scorecard)
- On theming: "The theme JSON carries far more than colours: button presets, visual styles and design tokens are all set at theme level so visuals inherit the design instead of being formatted one by one." — [the-world-of-peaches README](https://github.com/gusbavia/the-world-of-peaches) (near-identical sentence in the [scorecard README](https://github.com/gusbavia/city-sustainability-scorecard))
- On organising DAX: "Every measure lives in a themed folder so a first time reader can navigate by intent, not by scrolling one long list." The 223 measures sit in 14 numbered folders, starting with `01-accessibility-alt-text` and `02-tutorial-walkthrough` and ending with `14-helpers`. — [city-sustainability-scorecard README](https://github.com/gusbavia/city-sustainability-scorecard)
- Process philosophy (pbi-project-hub, aimed at consultants): "Capture reasoning, not just outputs"; "Documentation during, not after"; "Per-client isolation"; and the vault as "Your **thinking layer** — where reasoning happens before it becomes code". The delivery lifecycle runs "briefing → discovery → wireframe → design system → build → UAT → prod → handover". — [pbi-project-hub philosophy.md](https://github.com/gusbavia/pbi-project-hub/blob/main/references/philosophy.md), [README](https://github.com/gusbavia/pbi-project-hub/blob/main/README.md)
- Open-source attitude: "Use it, learn from it, ship your own version. A mention is appreciated but not required." (MIT licence) — [the-world-of-peaches README](https://github.com/gusbavia/the-world-of-peaches)
- In the 30-day series (Day 1, solar farm), he reportedly frames each dashboard as a problem first ("why a farm underperforms and what to fix first") and treats the visual as the navigation: an isometric 3D model of the site where clicking a faulty inverter is faster than finding its ID in a filter. — **[snippet only]**, from search summaries of LinkedIn posts by Gus and by people rebuilding his design (e.g. [Olamilekan Ridwan profile](https://www.linkedin.com/in/olamilekan-ridwan/), [Gus's profile](https://www.linkedin.com/in/gusbavia/))

### Inferences
- His recurring formula is: problem or question, then wireframe and visual design outside Power BI, then a token-based theme, then components, then fitting them into Power BI. Expect series posts to open with a business question ("what to fix first") and to treat the visual as the interface rather than decoration.
- "Folders as questions" and "navigate by intent" suggest he teaches model and measure organisation as part of design, not just the visual layer.

### Gaps
- No interview, podcast or recorded talk transcript with his own words turned up (searched in English; Spanish/Portuguese queries returned nothing relevant either). His site's About/"story" pages could not be read (host blocked).
- The original wording of the series posts could not be verified, because LinkedIn returns a CAPTCHA.

## What tools, visuals and techniques does he recommend, and which does he warn against?

### Takeaway
He recommends HTML Content (Daniel Marsh-Patrick) for DAX-generated HTML/CSS components, SVG authored in DAX (buttons, icons, waffles, KPI towers), field parameters, theme-level design tokens, alt-text measures, normalisation before compositing, PBIP/TMDL source and AI agents (Claude Skills). He warns against bookmark sprawl, per-visual formatting, pure red/green, more than 7 colours, 3D effects or gradients in data visuals, background images behind data, and fixed-width cards.

### Cited Findings
- **HTML Content visual**: "The one third party visual used, HTML Content by Daniel Marsh-Patrick, vendored for reference". There are 74 HTML component templates (scorecard) and 17 (Peaches), each with its CSS split out and `<!--{DAX}-->` placeholders where DAX injects values. — [scorecard README](https://github.com/gusbavia/city-sustainability-scorecard), [peaches README](https://github.com/gusbavia/the-world-of-peaches)
- Reuse recipe: "Replace each `<!--{DAX}-->` marker with your own value, colour token or measure output … feed the assembled string to an HTML rendering visual sized to the same container proportions." — [peaches README](https://github.com/gusbavia/the-world-of-peaches)
- **SVG in DAX and specific components**: "Dynamic layers driven by field parameters, SVG buttons authored in DAX, waffle charts, KPI towers, alt-text measures for accessibility". The Peaches `dax/` folder has paired measures such as `Explore-Button` / `Explore-Button-Hover`, `Close-Icon-SVG` / `Close-Icon-Hover-SVG`, `Production-Waffle`, `KPI-Trade-Tower`, plus a `Tutorial-Guide` per page. — [the-world-of-peaches repo](https://github.com/gusbavia/the-world-of-peaches)
- **Alt-text measures**: each visual has a companion `…-Alt-Text.dax` measure that builds a dynamic sentence, e.g. "KPI row: Production …M t, Export $…B, Import $…B, Balance ±$…B. Year …". — [Page-1---0011---KPI-Row-Alt-Text.dax](https://github.com/gusbavia/the-world-of-peaches)
- **Bookmarks**: used only for the guided tutorial and close states ("bookmarks (tutorial flow, close states)"), with field parameters handling the dynamic layer "instead of bookmark sprawl". — [peaches README](https://github.com/gusbavia/the-world-of-peaches). Note: the round-1 judges reportedly praised his "clever application of bookmarks" **[snippet only]** ([Fabric Community winner post](https://community.fabric.microsoft.com/t5/Contests-Gallery/World-Champion-Winner-The-world-of-peaches-by-Gus-Bavia/m-p/5135424)), so his position is "bookmarks for narrative/tutorial, field parameters for state", not "no bookmarks".
- **Embedded tutorials / onboarding**: both reports ship "the embedded tutorial" / "multi page guided tutorial", and DAX folder `02-tutorial-walkthrough` holds the step content. — [scorecard README](https://github.com/gusbavia/city-sustainability-scorecard)
- **Imagery and motion**: "Images and video loops are served from a public CDN and load automatically" (Peaches), and there is a "video intro HTML" (scorecard `06-html-visuals`). — [peaches README](https://github.com/gusbavia/the-world-of-peaches), [scorecard README](https://github.com/gusbavia/city-sustainability-scorecard)
- **Theme generator (pbi-theme)**: 3 brand colours produce a "37-Color Semantic Engine" (HSL-derived), "5 Canvas Background Layouts" as SVG, "21 Shape Presets", "9 Button Presets" with hover states, "WCAG Accessibility — protanopia, deuteranopia, tritanopia, achromatopsia, low vision, WCAG AA/AAA", "Light & Dark Mode", "Resolution-Aware Fonts" (1280x720 / 1920x1080) and a `{brand}-tokens.css` file for HTML visuals. — [pbi-theme README](https://github.com/gusbavia/pbi-theme)
- **HTML-in-Power BI rules** (his guide): "Inline styles only — no `<style>` blocks, no external CSS"; "No JavaScript — Power BI strips all `<script>` tags"; "Font stack: always start with `Segoe UI`"; "Use the client's theme colors"; "Test in the Service — some HTML renders differently in Desktop vs Service vs Embedded"; "Avoid CONCATENATEX over large tables — pre-aggregate first"; "ALWAYS use DIVIDE()". — [pbi-project-hub dax-html-guide.md](https://github.com/gusbavia/pbi-project-hub/blob/main/references/dax-html-guide.md). (This generic guide's "inline styles only" sits in tension with his championship components, which keep CSS in separate files that get assembled into the string. Both state the same goal of renderable markup.)
- **Responsive cards**: "Never fixed widths on cards". — [pbi-theme html-visuals.md](https://github.com/gusbavia/pbi-theme/blob/main/references/html-visuals.md)
- **Colour and typography rules**: "Maximum 7 colors per visual. If you need more, redesign the visual."; "Never use pure red (#FF0000) or pure green (#00FF00) — they're ugly and inaccessible."; WCAG AA "4.5:1 for text, 3:1 for large elements"; "Stick to 1-2 font families maximum"; hero KPI numbers "28-40pt"; "Custom fonts work in Desktop but may not render in the Service or embedded — test before committing"; "Create a separate `theme-dark.json`". Don'ts: "3D effects", "gradients in data visuals", "more than 7 colors per visual", "background images behind data", "WordArt-style text formatting". — [pbi-project-hub design-system.md](https://github.com/gusbavia/pbi-project-hub/blob/main/references/design-system.md)
- **Accessibility palette rules**: "AVOID: red-green pairs as adjacent dataColors"; for low vision, "lineStyles.strokeWidth minimum 2.5". — [pbi-theme accessibility.md](https://github.com/gusbavia/pbi-theme/blob/main/references/accessibility.md)
- **Source control format**: models are published as TMDL / PBIP folders (`src/Model`, `src/Report`, `src/StaticResources`). — [peaches repo](https://github.com/gusbavia/the-world-of-peaches)
- **AI agents**: both tooling repos are Claude Skills (Claude.ai / Claude Code). — [pbi-theme](https://github.com/gusbavia/pbi-theme), [pbi-project-hub](https://github.com/gusbavia/pbi-project-hub)
- **30-day series stack (Day 1)**: "three.js with real shadows, SVG charts, CSS glass, Outfit [font], and a 2D fallback", meaning the series dashboards are HTML dashboards and not native Power BI files. Others have rebuilt them in Power BI with Claude Code, one of them using two custom TypeScript visuals (site map, time scrubber), because "no native Power BI visual can draw an isometric site". — **[snippet only]**, search summaries of LinkedIn posts ([Olamilekan Ridwan](https://www.linkedin.com/in/olamilekan-ridwan/), [Cyril Fernando](https://www.linkedin.com/in/cyfernando/))

### Inferences
- The 30-day series appears to be an "HTML dashboard" series: concepts designed and prototyped in HTML/CSS/JS, which the community then ports to Power BI. This fits his "design before Power BI opens" principle. Expect recurring themes: problem-first framing, the visual as navigation, glassmorphism/CSS, a modern sans font (Outfit), SVG charts, graceful fallbacks, and Power BI portability via HTML Content and DAX.
- Bookmarks are a likely "do this instead" teaching point: field parameters for state, bookmarks only for the tutorial.

### Gaps
- No explicit statement found warning against specific Power BI visuals or vendors.
- No confirmation of which tools beyond three.js the later series days use.

## What resources does he offer, and what is free vs paid?

### Takeaway
Free (MIT, GitHub): both championship PBIX files with TMDL source, DAX and HTML components; the pbi-theme and pbi-project-hub Claude Skills. Paid or gated: a "members area" on gusbavia.com holding the six-episode breakdown of The World of Peaches (search snippets call it "The Peaches Playbook"). I could not verify prices.

### Cited Findings
- Free: The World of Peaches PBIX + "TMDL source, 45 DAX measures and 17 reusable HTML/CSS components", MIT. — [repo](https://github.com/gusbavia/the-world-of-peaches)
- Free: City Sustainability Scorecard (Round I) PBIX + "223 DAX measures organised into folders, 74 HTML components and the theme", MIT. — [repo](https://github.com/gusbavia/city-sustainability-scorecard)
- Free: pbi-theme Claude Skill (theme JSON of about 5,800 lines, SVG canvas, design-system PDF, CSS tokens, DAX HTML examples), MIT. — [repo](https://github.com/gusbavia/pbi-theme)
- Free: pbi-project-hub Claude Skill (Obsidian vault for Power BI consultants: discovery questions, design-system template, DAX+HTML guide, sprint board), MIT; "Yours forever. No subscription. No lock-in." — [repo](https://github.com/gusbavia/pbi-project-hub)
- Gated: "If you want the full story behind each decision, I wrote a six episode breakdown, available in the members area at gusbavia.com". — [peaches README](https://github.com/gusbavia/the-world-of-peaches). Also "Want more resources like this? Follow along and become a member at gusbavia.com". — [scorecard README](https://github.com/gusbavia/city-sustainability-scorecard)
- The site reportedly lists "The Peaches Playbook", "6 episodes · new drop every Wednesday", and describes "a serialized look at the design decisions, process, and storytelling behind my championship work, released across LinkedIn and the site". It also lists him as "Head of Data Visualisation" (LinkedIn headline shows insightfactory.ai). — **[snippet only]**, [gusbavia.com](https://www.gusbavia.com/), [LinkedIn](https://www.linkedin.com/in/gusbavia/)

### Inferences
- The model is free code plus a paid narrative/explanation. The 30-day series probably acts as a funnel toward membership.

### Gaps
- Membership price, tiers and episode titles are unknown (gusbavia.com blocked). I could not tell whether "The Peaches Playbook" is the same thing as the "six episode breakdown" (very likely, but unconfirmed).

## What do others (judges, community, Microsoft) highlight about his style?

### Takeaway
According to search snippets, the judges praised polish, thoughtful interactivity, clever bookmarks and colour/layout consistency. He was reportedly the only finalist chosen unanimously in Round 1. The community is actively reverse-engineering his designs ("método Gus Bavia"), often with Claude Code.

### Cited Findings
- Judges reportedly praised its "polish, thoughtful use of interactivity, clever application of bookmarks, beautiful color and layout consistency". — **[snippet only]**, [Fabric Community winner post](https://community.fabric.microsoft.com/t5/Contests-Gallery/World-Champion-Winner-The-world-of-peaches-by-Gus-Bavia/m-p/5135424)
- Finale held live at FabCon Atlanta in March 2026 (his site says March 18; another listing says March 19). He was selected in the first round and is described as "the only finalist chosen by unanimous judge agreement". This is his own site's claim, not independent. — **[snippet only]**, [gusbavia.com](https://www.gusbavia.com/); [Round 1 results blog](https://community.fabric.microsoft.com/t5/Power-BI-Community-Blog/Announcing-the-results-of-round-1-of-the-Power-BI-Dataviz-World/ba-p/4938838)
- The World of Peaches: a four-page report on global peach production and trade across 79 countries, using FAOSTAT data. — **[snippet only]**, [DataCamp "9 Power BI Dashboard Examples for 2026"](https://www.datacamp.com/blog/9-power-bi-dashboard-examples); FAOSTAT 2024 data confirmed in the [repo README](https://github.com/gusbavia/the-world-of-peaches)
- Community rebuilds: LinkedIn users rebuilt his Day 1 solar farm HTML dashboard in Power BI with Claude Code, crediting his original design. A public GitHub PR is titled "Brief del dashboard de nómina (método Gus Bavia)". — **[snippet only]**, [Olamilekan Ridwan](https://www.linkedin.com/in/olamilekan-ridwan/), [PatricRc/Claude-Demo-Powerbi PR #1](https://github.com/PatricRc/Claude-Demo-Powerbi/pull/1)

### Inferences
- His style signature, as others see it: polished, consistent and interactive (guided tutorials, hover SVG states, video/imagery), with heavy HTML/CSS craft inside Power BI.

### Gaps
- No Microsoft-authored editorial (e.g. Power BI blog feature or Reactor session) or judge-named quotes could be retrieved. The community site is behind Cloudflare and only snippets were seen.
- No Spanish/Portuguese-language interviews found.

### Series posts found
Only search-index summaries were available. Post URLs could not be retrieved (LinkedIn served a CAPTCHA), so each entry points to the profile and **must be verified**:
- Day 1 of 30: solar farm dashboard. Isometric 3D site model (three.js, shadows) used as navigation, a time scrubber replays the day, a stalled tracker row in Block 7 shows the cause with a "dispatch crew" action, plus SVG charts, CSS glass, Outfit font and a 2D fallback. Hook: "a solar farm can lose a good share of a sunny day and nobody notices until the monthly report". — [linkedin.com/in/gusbavia](https://www.linkedin.com/in/gusbavia/) **[snippet only]**
- Day 2: construction progress screen for a timber apartment building. — same profile **[snippet only]**
- Day 3: freight train load-limit dashboard. — same profile **[snippet only]**
- Day 4: spend-by-category view. — same profile **[snippet only]**
- Day 5: leave calendar. — same profile **[snippet only]**
- Day 6: load plan. — same profile **[snippet only]**
- Day 7: month-end close view. — same profile **[snippet only]**
- Day 8: site desk for a Sydney builder. — same profile **[snippet only]**
- Days 9–30: not found.
