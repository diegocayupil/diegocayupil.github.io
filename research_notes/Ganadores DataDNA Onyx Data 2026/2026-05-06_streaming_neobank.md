# Onyx Data #DataDNA 2026: May (Music Streaming) and June (UK Fintech Neobank / Zephyr Bank) winners

Method note: official challenge pages and the WordPress REST API (`/wp-json/wp/v2/challenges`, `/portfolios`, `/users`, `/media`) were queried with plain curl. The leaderboard was pulled through `admin-ajax.php?action=load_leaderboard_page` (pages 1–34, 830 contestants, saved in the session scratchpad). LinkedIn was only seen through WebSearch snippets (no 403 bypass). ZoomCharts material is excluded. **No official Onyx Data / Leon Gordon winners post was found for either edition.** The Onyx Data site does not publish winner names on these challenge pages. Per-person awards could only be partly reconstructed from leaderboard "wins" counts, the points scheme and LinkedIn snippets.

## Q1. Theme/dataset brief, prizes, sponsors, judging, timeline (both editions)

### Takeaway
Both editions share one template. Each ran from the 1st to the 24th of the month, the winners announcement was scheduled for 31 May and 30 Jun 2026, and the prize pool was "2 eBooks from Packt, The Data Analytics Interview Software worth $500". Entries were posted on LinkedIn tagging @OnyxData, @SmartFramesUI, @DataCareerJumpstart (and @packt on the page FAQ) with #dataDNA. Judging uses the "Judging Criteria for Power BI Reports" rubric plus an AI pre-score. No named judges are listed.

### Cited Findings
**May 2026 – "May 2026 DataDNA – Music Streaming Platform Performance Analytics Challenge"** (WP id 18355, created 2026-04-28; slug `may-2026-datadna-engagement-subscription-churn-content-performance-analytics-challenge`). High confidence, from the [official page](https://datadna.onyxdata.co.uk/challenges/may-2026-datadna-engagement-subscription-churn-content-performance-analytics-challenge/) and the [REST API](https://datadna.onyxdata.co.uk/wp-json/wp/v2/challenges/18355).
- Brief: "analyze an operational dataset from a mid-sized music streaming platform tracking user behaviour, content performance, and subscription activity across multiple markets… listening sessions, subscription lifecycle events, and supporting dimensions including users, artists, tracks, genres, devices, and geography. Your objective is to uncover growth opportunities, identify churn risks, and detect behavioural patterns — helping leadership increase retention, optimise revenue streams, and improve user engagement."
- Listed challenges: fragmented visibility across users, content and tiers; listening behaviour (duration, skips); subscription lifecycle (signup, upgrade, downgrade, churn); revenue signals (MRR changes, ad revenue, royalties); segment differences (age, country, device, tier); content performance (artists, tracks, genres, playlists); cross-dimensional tier × country × genre; fraud or anomalous listening.
- Timeline: begins 01/05/2026, deadline 24/05/2026, review 25–30 May, **winners announcement 31/05/2026**.
- Dataset: `DataDNA-Dataset-Challenge-Streaming-Analytics-User-Engagement-Subscription-Churn-Content-Performance.zip` (4.48 MB): https://datadna.onyxdata.co.uk/wp-content/uploads/2026/04/DataDNA-Dataset-Challenge-Streaming-Analytics-User-Engagement-Subscription-Churn-Content-Performance.zip . Download count 394 at the time of the query.
- Banner image: https://datadna.onyxdata.co.uk/wp-content/uploads/2026/04/DataDNA-Dataset-Challenge-MAY-2026.png
- Prize pool: "2 eBooks from Packt, The Data Analytics Interview Software worth $500!"

**June 2026 – "June 2026 DataDNA – UK Fintech Neobank Digital Transaction Health Monitor Analytics Challenge"** (WP id 18459, created 2026-05-31). High confidence, from the [official page](https://datadna.onyxdata.co.uk/challenges/june-2026-datadna-uk-fintech-neobank-digital-transaction-health-monitor-analytics-challenge/) and the [REST API](https://datadna.onyxdata.co.uk/wp-json/wp/v2/challenges/18459).
- Brief: "analyze a transactional dataset from a UK-based fintech neobank tracking customer activity, transaction performance, fraud exposure, and fee revenue across digital banking channels… customer profiles, transaction types, merchant categories… regions, devices, channels, and KYC status… helping Risk, Finance, Product, and Compliance teams improve transaction success rates, reduce revenue leakage, strengthen fraud controls…"
- Listed challenges: segments Starter / Standard / Premium / Business; Declined and Reversed transactions; fee revenue leakage; KYC vs non-KYC; merchant category risk; segment × channel × merchant category × region.
- The fictional bank "Zephyr Bank" and the ~1,500 H1-2026 transactions come from participant descriptions, e.g. [Ibukun Egwuogu entry](https://datadna.onyxdata.co.uk/portfolios/zephyr-bank-transaction-health-monitor-2/) ("Analysed 1,500 digital transactions…") and [portfolio 18783](https://datadna.onyxdata.co.uk/portfolios/zephyr-bank-h1-2026-transaction-health-dashboard-2/).
- Timeline: 01/06/2026 to 24/06/2026, review 25–30 June, **winners announcement 30/06/2026**.
- Dataset: `DataDNA-Dataset-Challenge-2026-06-UK-Fintech-Neobank-Digital-Transaction-Health-Monitor.zip` (30 KB): https://datadna.onyxdata.co.uk/wp-content/uploads/2026/05/DataDNA-Dataset-Challenge-2026-06-UK-Fintech-Neobank-Digital-Transaction-Health-Monitor.zip . Download count 399.
- Banner image: https://datadna.onyxdata.co.uk/wp-content/uploads/2026/05/DataDNA-Dataset-Challenge-JUNE-2026-1.png
- Prize pool: identical ("2 eBooks from Packt, The Data Analytics Interview Software worth $500!").

**Common to both** (high confidence, from the same pages):
- Submission: follow Onyx Data on LinkedIn, then post a single image tagging @OnyxData, @SmartFramesUI and @DataCareerJumpstart with #dataDNA. The FAQ also lists @packt. The implied sponsors and partners are Packt (eBooks), SmartFrames UI and Data Career Jumpstart; the prize software sponsor is not named.
- Judging rubric "Judging Criteria for Power BI Reports":
  1. Ease of understanding (max 10)
  2. Ease of use: cross-filtering, drill-down, tutorial overlays (max 14)
  3. Design (max 10)
  4. …
- An AI review scores storytelling, design, technical depth and insights within 30 minutes. Certificates are emailed to winners.
- Award / points scheme ([Leaderboard](https://datadna.onyxdata.co.uk/leaderboard/)): Winner 100 pts, Runner Up 50 pts, Special Recognition 30 pts each, Participant 10 pts.
  - Special Recognition awards: Creative Head, Storyteller, Problem Solver, Accessibility.
  - Problem Solver: "Awarded for analytical depth and meaningful insights…"
  - Historical totals include ZoomCharts points; that data is excluded here.
- Judges: none named on either page or in the API. No judge comments found.

### Inferences
- The format points to one "Winner", several "Runner Up"s and up to four special certificates per edition. Older 2024 Onyx posts used a "winner + runners-up" format, e.g. the [July 2024 doc](https://www.scribd.com/document/893326929/Onyx-Data-DataDNA-Challenge-July-Winners-2024-1722453983). That post is not in scope, only a format reference.

### Gaps
- No judges named. No webinar or sponsor names beyond the LinkedIn tags. The prize software vendor is unnamed.

## Q2. May 2026 (Music Streaming): who won? Official posts?

### Takeaway
A LinkedIn snippet (a post seen on Junaid Zubairi's activity) says the "Onyx #DataDNA May 2026 challenge is officially complete" and names **Aderemi Dairo** as winner "with runners-up". This matches **Sodiq Aderemi Dairo**, who has exactly 1 leaderboard win and a May entry. Medium confidence. Runner-up and special-award names were not recovered, and no official Onyx Data post URL was found.

### Cited Findings
- WebSearch snippet: a LinkedIn post shared by Junaid Zubairi says the Onyx #DataDNA May 2026 challenge is "officially complete and the judgement is out" and names winner **Aderemi Dairo** with runners-up. The snippet's age metadata is inconsistent. Medium-low confidence, single snippet. — [LinkedIn (Junaid Zubairi profile, where the snippet surfaced)](https://www.linkedin.com/in/junaid-zubairi-379219b/)
- Leaderboard: **Sodiq Aderemi Dairo**, rank 23, 160 pts, **1 win**, profile slug `sodiq-aderemi-dairo`. High confidence for the data itself. — [Leaderboard](https://datadna.onyxdata.co.uk/leaderboard/) / [profile](https://datadna.onyxdata.co.uk/profile/?uwp_profile=sodiq-aderemi-dairo)
- His DataDNA portfolio has only two entries:
  - May: "Music streaming performance analytic" (id 18431, 2026-05-22)
  - July 2026: "Global Ai adoption workforce displacement index"
  - — [profile](https://datadna.onyxdata.co.uk/profile/?uwp_profile=sodiq-aderemi-dairo)
- May project, "Music streaming performance analytic". — https://datadna.onyxdata.co.uk/portfolios/music-streaming-performance-analytic/
  - Image: https://datadna.onyxdata.co.uk/wp-content/uploads/2026/05/5644_1782212381.png
  - Power BI; custom DAX for MRR, ARPU, churn rate and skip rate by tier; cohort-retention matrix; bubble map.
  - Quote: "The churn rate… 66.1% with over $2,400 in revenue actively at risk every month."
  - — [portfolio API](https://datadna.onyxdata.co.uk/wp-json/wp/v2/portfolios/18431)
- Points check: 160 = 2 participations (20) + 1 win (100) + 40 more. The extra 40 could be a 30-pt special plus another participation, but that cannot be pinned down. Low confidence. — [Leaderboard rules](https://datadna.onyxdata.co.uk/leaderboard/)
- Entry number: not published (no numbered entries post found).
- LinkedIn profile URL / LinkedIn post URL: not found in snippets.
- Other May entrants (26 portfolio entries, 1–24 May 2026), from the [portfolio API](https://datadna.onyxdata.co.uk/wp-json/wp/v2/portfolios?after=2026-04-28T00:00:00&before=2026-07-25T00:00:00&per_page=100):
  - Kate Ch; Salam Kling; Gaurav Kumar; Victoria Shimanovich; Sherif Olalekan; Adigun Samuel; Richard Samuel Yaw Okai
  - Gori Omotola; manjiri; Thu Jais; Shubham Sharma; Habeeb Ajao; Brenda Loznik; Suleman Abdulmalik
  - Akashdeep Dam; Margie Verduzco; Gyanankur; Md Mizanur Rahman Nayan; Krishanu Srimani; Aliyas
  - Nnamdi Nwankwo; Andreina Jimenez Paulino; Johanna Ezedinma; idowu joshua
  - None of these has a leaderboard win, so none appears to be the May "Winner".
  - One AI search summary claimed that "portfolio pages credit Gori Omotola" for the May winner. This is unsupported: the page cited is just Gori Omotola's own entry ([music-streaming-dashboard-2](https://datadna.onyxdata.co.uk/portfolios/music-streaming-dashboard-2/)), and she has 0 wins. Treat it as noise.

### Inferences
- Sodiq Aderemi Dairo is most probably the May 2026 Winner. Two independent signals agree: the LinkedIn snippet naming "Aderemi Dairo" and his single leaderboard win, with his only other entry being July. Medium confidence.
- Possible runner-ups or special awards can be guessed from leaderboard points left over after participation (10/entry), but participation points don't map 1:1 to portfolios, so this is too noisy to name anyone.
  - Examples with unexplained points: Brenda Loznik (90 pts, 1 portfolio, May); idowu joshua (200 pts, 1 portfolio, May).
  - These are leads only, not claims.

### Gaps
- Official Onyx Data / Leon Gordon LinkedIn announcement URL for May 2026 not found.
- Names of the May runner-ups and Creative Head / Storyteller / Problem Solver / Accessibility recipients not found.
- Judge comments not found.
- Sodiq's LinkedIn URL and country not found. The "Aderemi"/"Sodiq" names suggest Nigeria, but this is unverified.

## Q3. June 2026 (UK Fintech Neobank / Zephyr Bank): who won? Special awards?

### Takeaway
No official winners post was found.
- **Ibukun Egwuogu** is the strongest Winner candidate (medium confidence). Her single DataDNA entry is June's "Zephyr Bank — Transaction Health Monitor", and her leaderboard shows exactly 110 pts = 10 participation + 100 Winner, with 1 win.
- **Chinyere Obi** posted on LinkedIn that she earned **"The Problem Solver"** badge for the June 2026 #DataDNA challenge (medium confidence, own-post snippet).
- **Gabriele Toscano** (1 win) is reported in search as a winner of the *July* 2026 AI Adoption challenge, not June. His June entry may account for part of his other points, but this is unconfirmed.

### Cited Findings
- **Ibukun Egwuogu**: leaderboard rank 41, 110 pts, **1 win**.
  - DataDNA profile lists a single portfolio: "Zephyr Bank — Transaction Health Monitor" (id 18555, 2026-06-22).
  - High confidence for the data. — [Leaderboard](https://datadna.onyxdata.co.uk/leaderboard/); [profile](https://datadna.onyxdata.co.uk/profile/?uwp_profile=ibukunegwuogu)
  - Project link: https://datadna.onyxdata.co.uk/portfolios/zephyr-bank-transaction-health-monitor-2/
  - Image: https://datadna.onyxdata.co.uk/wp-content/uploads/2026/06/5706_1782146189.jpg
  - Description: "diagnose a 15% completion rate, a £1.19M fraud exposure concentrated in four KYC-verified accounts, and bilateral fee errors totalling £1,111…" It is a three-stage Power BI workflow (Executive Overview, Deep Dive, Customer Investigation drill-through) built with Figma backgrounds, 80+ DAX measures and custom SVG visuals. — [portfolio API](https://datadna.onyxdata.co.uk/wp-json/wp/v2/portfolios/18555)
  - LinkedIn snippet: a post about "only 15% of 1,500 transactions complete" was described as the "Onyx Data DataDNA June 2026 Visualization Challenge". It surfaced on a repost feed, so the attribution is inferred. Low-medium confidence.
  - Other portfolios: https://www.datascienceportfol.io/Ibukun_egwu and https://ibukun-egwuogu-portfolio.netlify.app/ ("Data Analyst… DCA × DataCamp 2026 Scholarship").
  - LinkedIn profile URL and post URL not recovered.
- **Chinyere Obi** — "The Problem Solver" (June 2026). Medium confidence; WebSearch snippets of her own LinkedIn activity say she "earned The Problem Solver badge in the #DataDNA challenge for June 2026", with an inconsistent date.
  - LinkedIn profiles surfaced: https://ng.linkedin.com/in/chinyere-obi (headline variants "Data Analyst", "DataVerse Africa") and https://www.linkedin.com/in/chinyereobi/ ("Caelestis Limited"). It is unclear which one is canonical.
  - Description: Data Analyst / Tableau Developer, Nigeria (ng subdomain).
  - Project: "Zephyr Bank: Transaction Health Intelligence Dashboard" (id 18587, 2026-06-24, Tableau; sections Executive Overview, Fraud & Risk Intelligence, Revenue & Fee Health, Customer…). — https://datadna.onyxdata.co.uk/portfolios/zephyr-bank-transaction-health-intelligence-dashboard/
  - Image: https://datadna.onyxdata.co.uk/wp-content/uploads/2026/06/137_1782327026.jpg
  - Her post also mentions sharing spatial files (QGIS projection) for Tableau.
  - Conflict: her leaderboard total is 70 pts with 0 wins and 7 site portfolios, so the arithmetic does not clearly show a +30 special. Participation points don't map 1:1 to portfolios, so this is not disconfirming. — [profile](https://datadna.onyxdata.co.uk/profile/?uwp_profile=chinyereobi)
- **Gabriele Toscano**: leaderboard rank 14, 200 pts, 1 win.
  - Portfolios: "June 26 Challenge" (id 18565, 2026-06-23, "Zephyr bank challenge") and "The AI Reskilling Gap" (July 2026).
  - Search summary said he is a winner of the Global AI Adoption Workforce Displacement Index (July) challenge, not June.
  - Points: 200 = 20 participation + 100 win + 80 more (e.g. 50 Runner Up + 30 special). This hints he may also have been a runner-up or special recipient in June or July. Low confidence.
  - June image: https://datadna.onyxdata.co.uk/wp-content/uploads/2026/06/5719_1782209090.jpg
  - Project: https://datadna.onyxdata.co.uk/portfolios/june-26-challenge/
- **SYED IMRAN HOSSEN** (rank 9, 240 pts, 0 wins) entered June ("Zephyr Bank 2026 Transaction Health Monitor Dashboard", https://datadna.onyxdata.co.uk/portfolios/zephyr-bank-2026-transaction-health-monitor-dashboard/). No evidence of a June award. — [Leaderboard](https://datadna.onyxdata.co.uk/leaderboard/)
- **Surabhi Mahawar** (UAE) shared a June 2026 #DataDNA submission, "Zephyr Bank – UK Fintech Neobank Digital Transaction Health Monitor". This is participation only, with no award evidence. — [LinkedIn profile snippet](https://www.linkedin.com/in/surabhi-mahawar-26645456/)
- About 50 June portfolio entries exist (2026-06-04 to 06-24). Among the leaderboard-win holders, only Ibukun Egwuogu and Gabriele Toscano have June entries. — [portfolio API](https://datadna.onyxdata.co.uk/wp-json/wp/v2/portfolios?search=zephyr&per_page=100)
- Leads for runner-up or special awards (unexplained leaderboard points; low confidence, not claims):
  - sanju yadav (120 pts, entries only June and July)
  - opelobami / Opeyemi Ayodeji (120 pts, entries Apr and Jun)
  - Lina Milyutina (100 pts, entries Jun and Jul)
  - Jude Onuh (90 pts)
  - Pelumi (80 pts)
  - — [Leaderboard](https://datadna.onyxdata.co.uk/leaderboard/)

### Inferences
- June 2026 Winner is probably Ibukun Egwuogu (medium confidence). The points arithmetic (exactly 10 + 100), a single entry, and a LinkedIn snippet tying her post to the June challenge all agree.
- Chinyere Obi is a probable Problem Solver for June 2026 (medium confidence).

### Gaps
- No official Onyx Data / Leon Gordon June 2026 winners post URL found, and no "Top 5" or runner-up list.
- No Creative Head, Storyteller or Accessibility recipients identified for June.
- No judge names or comments. No entry numbers.
- Ibukun's LinkedIn profile and post URLs not recovered. Ibukun's country is not confirmed (Nigerian-style name, unverified).
- The gap between the 30 Jun announcement date and the leaderboard state (scraped late Nov 2026) cannot be tied to specific posts.
