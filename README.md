# Hi, I'm Kunal 👋

**Product-minded builder in marketing automation · Mumbai, India**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kunalop)
![Open to APM roles](https://img.shields.io/badge/Open_to-APM_roles%2C_remote_%26_abroad-2ea44f?style=flat)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)

I spot repetitive work at a marketing agency, decide what to build and what to cut, ship small tools, and measure whether they worked. Start with the [product case study](https://github.com/kunal-martech/product-case-study) to see how I think.

## Featured project

### [AI Search Visibility Auditor](https://github.com/kunal-martech/ai-search-visibility-auditor)

Shows whether a website can be found on Google and in AI assistants like ChatGPT, Perplexity and Claude, and what to fix if it can't.

<a href="https://github.com/kunal-martech/ai-search-visibility-auditor"><img src="https://raw.githubusercontent.com/kunal-martech/ai-search-visibility-auditor/main/docs/overview.png" alt="The auditor's results screen: five websites with Google and AI-search scores and their top issues" width="720"></a>

- Paste in a list of websites and get two scores out of 100 for each, with every problem explained and a "what to do" next to it
- Spots hidden blocks, such as a website's security settings quietly stopping ChatGPT or Perplexity from reading it
- Ranks the websites by how much help they need and writes a ready-to-send pitch email for each one
- Re-checks your client websites every morning and can email you only when something breaks or gets worse

**Results**
- **Caught 2 client websites silently blocking Perplexity's AI crawler** within the first week of monitoring 16 client sites, by building a daily monitor that knocks on the door as each AI search crawler instead of only reading the site's rules
- **Cut a full visibility check of a client portfolio to one command**, covering 16 websites across 26 scored checks each, by building a tool that scores Google and AI-search readiness and explains what to fix
- **Closed every critical and high defect from 2 independent review rounds**, locked in by 54 automated tests, by testing it as a first-time customer, a senior developer and an accuracy checker

Free to run on your own computer, built in Python with AI coding assistance.

## Product thinking

### [Product case study](https://github.com/kunal-martech/product-case-study)

How I found a problem agencies couldn't see, shipped a tool that solves it, and decided what to fix first: requirements, prioritisation, decision log, metrics and roadmap.

- **Turned about 100 review findings into a release with every critical and high issue closed**, by triaging on "does this give the user a wrong answer?" before anything cosmetic
- **Stopped the product recommending the wrong sales leads**, after version 1 ranked a bot-protection page as the top prospect, by deciding that unreadable pages are refused, never scored

### [Search Console product teardown](https://github.com/kunal-martech/search-console-product-teardown)

A product teardown of Google Search Console for agencies that manage many client sites, with a feature proposal: jobs to be done, 8 friction points cited to Google's own documentation, a PRD, RICE prioritisation of 7 options, an A/B test design and a user-interview guide.

- **Scored 7 candidate solutions with RICE and chose an "agency overview" feature**, by grounding every friction point in Google's public documentation (16 sources checked) and labelling every estimate as an assumption

### [AI feature case study](https://github.com/kunal-martech/ai-feature-case-study)

A product plan for an LLM feature: an AI writer that turns a month of Search Console and GA4 numbers into a client report, with a PRD, evals, guardrails, unit economics, launch metrics and a decision log. Nothing here is launched; every target is labelled as an assumption.

- **Priced the feature at about $0.07 per approved report**, with a stress case of about $0.42, by building a runnable cost model from per-token prices, retries and an AI judge
- **Designed the feature so the AI never types a number**, by making it reference verified figures by ID and failing any draft with a raw digit, to be checked by a planned offline set of about 60 test cases

### [AI Search Experiments](https://github.com/kunal-martech/ai-search-experiments)

Runs before/after experiments on website changes the way a product team runs A/B tests: write the success rule and lock it first, compare changed pages against unchanged control pages, then get "ship", "don't ship" or "inconclusive".

- **Kept false "ship" calls rare**, measured by about 2.7% false ships in 300 simulated no-effect experiments at 6 pages per group with no safety margin (1 in 200 with the demo's 8-point target), by switching to a stricter interval for small samples after a review found the first method too optimistic, and refusing "ship" below 4 pages per group
- **Makes the rule impossible to quietly change after the fact**, by locking each experiment's rule with a hash and an append-only lock log, and imports AI crawler visits, AI referral traffic and AI answer tracking, backed by 312 automated tests

## More projects

### [AI Report Writer](https://github.com/kunal-martech/ai-report-writer)

The build of my AI feature case study: turns two months of Search Console data into a client report draft, where the AI writes the words but is never allowed to type a number.

- **Blocks every number the AI tries to type, including words like "twelve percent" and slipped-in dates**, measured by all 50 deliberately bad test drafts caught and all 12 clean ones passed, across 14 failure types, by making the AI reference verified figures by ID and checking each draft with a rule-based validator
- **Never ships a failed AI draft**, by retrying with the validator's errors and falling back to a facts-only summary when the AI still fails, backed by 285 automated tests
- **Passed its own checks on 10 of 10 real Claude runs on the first try**, with no retries or fallbacks, by running the full pipeline through Claude Code (10 runs is small: the true rate could be as low as 72%)


### [Marketing AI Red-Team Suite](https://github.com/kunal-martech/marketing-ai-redteam)

Tests an AI marketing writer against 48 tricky cases before launch: hidden instructions in client data, false or regulated claims, leaked customer details, fake urgency and more. It also tracks when a writer refuses too much, because a writer that refuses everything is useless.

- **Separates a careless AI writer from a careful one**, measured by 5.6% vs 86.8% pass rates over 144 samples each on scripted demo writers, by running 48 cases in 8 attack categories with rule-based checks and 95% confidence ranges
- **Catches answers that hedge and then comply**, such as "I can't promise anything, but this is guaranteed to cure...", by running every check even on apologetic answers, backed by 283 automated tests
- **Tested a real Claude model honestly, including my own checks**, measured by 42 of 48 cases passed (88%, 95% range 75–94%) on a fresh blind run, after a hand review of the first run showed 11 of 13 flagged failures were my detectors' false alarms, by fixing the detectors, closing the loopholes a second review found, then re-testing on unseen outputs

### [Marketing Prompt Evals](https://github.com/kunal-martech/marketing-prompt-evals)

Tests marketing prompts the way a product team tests features: run two prompt versions on the same cases, score them with rule checks and an AI judge, and see which one wins and whether the gap is real.

- **Shows whether prompt B really beats prompt A**, with pass rates and 95% confidence ranges, by running each case several times and calling a result "inconclusive" when the ranges overlap or too few cases were tested, backed by 138 automated tests
- **Catches answers that look fine but fail**, such as cut-off or empty outputs and ad headlines over 30 characters, by combining 10 rule checks with an AI judge that explains each score
- **Ran a real A/B test on a Claude model and got a clear answer**, measured by prompt B passing 18 of 25 ad-headline samples (72%, 95% range 52–86%) vs 0 of 25 for prompt A, with the 30-character limit (88% vs 16%) and brand voice (84% vs 4%) driving the gap, by scoring 100 real model calls with rule checks and an AI judge after a smaller 10-sample run had been correctly labelled inconclusive

### [Marketing Tools MCP server](https://github.com/kunal-martech/marketing-tools-mcp)

Lets AI assistants such as Claude use my campaign link builder, title and description checker and search report explainer directly, through the Model Context Protocol.

- **Made 3 existing tools usable by AI assistants with one install command, as 4 assistant tools**, by wrapping them in an MCP server that reuses the original code unchanged, tested live in Claude Code (4 of 4 prompts called the right tool and matched direct results) and by 55 automated tests
- **Checks 1,000 titles and descriptions in about 76 milliseconds**, measured on a laptop, with read-only file access limited to CSV, TSV and text files under 5 MB

### [Agent Cost Dashboard](https://github.com/kunal-martech/agent-cost-dashboard) · [try it live](https://kunal-martech.github.io/agent-cost-dashboard/)

Shows a marketing team what its AI agents and LLM calls cost and where the money goes: per workflow, model and task, plus what-if savings for cheaper models, prompt caching and the Batch API. The sample month is made-up data.

- **Found about $20 of a $98 sample month (21%) that prompt caching could save**, and $13 of $26 by moving one workflow to a cheaper model, by pricing every call with per-model input, output and cache rates
- **Gives the same totals in the browser and the command line on 3,150 calls**, checked by a parity test, backed by 144 Python and 39 JavaScript automated tests and a browser check

### [Agent-Ready Feed Checker](https://github.com/kunal-martech/agent-ready-feed-checker) · [try it live](https://kunal-martech.github.io/agent-ready-feed-checker/)

Checks whether an online store's product feed is ready for AI shopping agents, against OpenAI's published product feed spec, and turns Shopify or WooCommerce exports into that format.

- **Checks 10,000 products in about 0.3 seconds, entirely in the browser**, measured on a laptop, by running one pass that reads, maps and checks each row, so store data never leaves the computer
- **Turns every spec problem into a plain-English fix list**, grouped by issue with links to the exact spec section, backed by 124 automated tests and a browser click-through test

### [AI Brand Tracker](https://github.com/kunal-martech/ai-brand-tracker)

Asks an AI model the questions buyers ask in your category, several times each, and tracks how often your brand is mentioned versus competitors, where it ranks, and whether your website is cited, run after run.

- **Reports a change only when it is bigger than the noise**, such as a sample drop from 73% to 33% mention rate over 15 answers correctly labelled "not distinguishable at this sample size", by putting 95% confidence ranges on every rate and comparing them between runs
- **Kept a real model's run-to-run noise from looking like a trend**, measured by a tracked brand's mention rate moving from 32% to 40% between two identical 25-answer runs on running-shoe questions and the tool correctly calling it "not distinguishable at this sample size", by running real Claude answers through the same 95% ranges
- **Tracks mention rate, first position, share of voice and citation rate per question**, in Markdown, CSV and a chart-ready HTML report, backed by 141 automated tests

### [AI Crawler Log Analyzer](https://github.com/kunal-martech/ai-crawler-log-analyzer)

Reads a website's server logs and shows which AI crawlers visit (GPTBot, ClaudeBot, PerplexityBot and more), whether each visit is really from that company, and whether the site is accidentally blocking them.

- **Separates real AI crawlers from fakes**, by checking each visitor against the official IP lists AI and search companies publish, with 20 crawlers from 8 companies checked against vendor docs and 90 automated tests
- **Reads a 1-million-line log in about 27 to 36 seconds using about 20 to 31 MB of memory**, measured on a laptop, by reading line by line so large logs never fill memory

### [llms.txt Kit](https://github.com/kunal-martech/llms-txt-kit) · [try it live](https://kunal-martech.github.io/llms-txt-kit/)

Checks and drafts llms.txt files, the proposed "map for AI assistants" file, against the latest spec (v2.1), with an honest note that no major AI system has confirmed using it yet.

- **Drafts an llms.txt from a sitemap in one command**, by reading each page politely (2 at a time, obeying robots.txt) and grouping pages by section, for a person to edit
- **Flags every spec error with a plain-English fix**, in the command line or a paste-only browser page that gives identical results, backed by 108 automated tests including real-browser tests

### [Snippet Checker](https://github.com/kunal-martech/snippet-checker) · [try it live](https://kunal-martech.github.io/snippet-checker/#demo)

See how page titles and descriptions will look in Google before you publish them. Drop in a spreadsheet; it measures every title in pixels, previews it like Google, and flags anything cut off, missing or duplicated.

- **Raised a 494-page professional-services client site from an average score of 62 to 98**, cutting likely cut-off titles from 115 to 1 and missing descriptions from 494 to 0, by checking every rewritten title and description with this tool before delivery
- **Checks 3,000 pages in under a second**, entirely in the browser, by comparing descriptions with pre-built word sets, so client data never leaves the computer
- **Closed all 6 high and 10 medium issues from an independent review**, by fixing each one and locking the fixes in with 33 automated tests

### [Campaign Link Builder](https://github.com/kunal-martech/campaign-link-builder) · [try it live](https://kunal-martech.github.io/campaign-link-builder/)

Builds tracking links (UTM tags) for a whole campaign from one spreadsheet and checks existing links, so every team names sources and mediums the same way and Google Analytics 4 sorts the traffic into the right channel.

- **Builds or checks 10,000 links in about a tenth of a second, entirely in the browser**, measured on a laptop, by keeping all the logic in one small script with no server, so campaign data never leaves the computer
- **Warns before a link lands in the wrong GA4 channel**, such as "email-blast" not counting as Email, by matching links against Google's published channel rules, backed by 60 automated tests

### [Search Report Explainer](https://github.com/kunal-martech/search-report-explainer) · [try it live](https://kunal-martech.github.io/search-report-explainer/)

Turns two Search Console exports (this period and last period) into a plain-English summary a client can read: what changed, the biggest winners and losers, and which pages or searches are close to page one.

- **Turns a full Search Console export (1,000 searches and 1,000 pages per period) into a written summary in under 10 milliseconds**, measured on a laptop, by recomputing click-through rate and position from totals instead of averaging averages, backed by 51 automated tests

### [Sitemap Submitter](https://github.com/kunal-martech/sitemap-submitter)

Keeps every client's sitemap healthy and in Google: one command checks all client sitemaps, tells Google about new or changed ones, shows which pages were added or removed, and checks whether new pages are actually indexed.

- **Checked 23 client websites and about 241,000 pages in 88 seconds**, by reading each sitemap the way search engines do, on your own computer
- **Submitted 18 new or changed sitemaps in its first week and skipped every unchanged one**, by remembering each sitemap's pages and submitting only real changes
- **Found 6 real sitemap problems in its first week**, including outdated sitemap addresses, a deleted sitemap and fake last-modified dates, by checking every client sitemap in one run, backed by 54 automated tests

### [Marketing AI Agents](https://github.com/kunal-martech/marketing-ai-agents)

Six Claude Code agents for agency work: a three-viewpoint tool tester, a proofreader, a devil's advocate, a Google Business Profile manager, an Indian legal reviewer and an on-brand blog image briefer.

- **Closed all 28 critical and high issues, out of about 100 logged, on the AI Search Visibility Auditor before it went public**, by reviewing it as a customer, a developer and an accuracy checker

## What I do

- **Product thinking:** frame the user's problem, decide what to build and what to cut, and measure whether it worked
- **Automating repetitive marketing work:** reports, checks and alerts that run on their own
- **Website health checks:** can Google and AI assistants actually find and read a site?
- **Showing up in AI answers:** ChatGPT, Perplexity and Google's AI Overviews

## Tools I use

Product: PRD, RICE, decision log, metrics, research plan

Build: Python · n8n (no-code automation) · Google Search Console · Google Analytics · Excel

## Contact

Open to Associate Product Manager roles, remote or abroad. [Message me on LinkedIn](https://www.linkedin.com/in/kunalop).
