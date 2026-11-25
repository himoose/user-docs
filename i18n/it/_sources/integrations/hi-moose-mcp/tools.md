# Tool reference

Every tool Hi, Moose MCP offers a connected app, with what it takes and what comes back. You do not call tools yourself: the app picks the tool from what you ask. This page tells you what to ask for and what to expect.

Every tool except `list_projects` and `get_result` takes a **project**, by the name shown in Hi, Moose. Say the project name in your request when you have more than one, for example "for the Acme project".

## How long things take

| Tool | Typical time |
|---|---|
| List projects, briefs, drafts | A few seconds |
| Check site coverage | Under a minute |
| Find site pages | About a minute; a few minutes on a large site |
| Visibility check, read an answer | A few seconds |
| Opportunities list | A few seconds to a minute |
| Competitor gap analysis | One to two minutes |
| Tracked list, visibility summary, results list | A few seconds |
| Search Console connection check, Search Console query | A few seconds |
| Content brief, draft, FAQs, key points, featured image | One to three minutes |
| Draft review | One to two minutes |
| Technical page check | One to three minutes |
| AEO audit | Two to four minutes |
| Content refresh | Three to six minutes |
| Internal links | About a minute |
| Audio episode | 5 minutes for short, 9 for standard, 15 for deep |

When a tool takes longer than the app will wait, it answers "still working" with a job id. The app then uses `get_result` to pick the finished work up; ask it to check again if it does not.

## Projects and Library

### list_projects

Lists the Hi, Moose projects you can work on. Every other tool needs a project, so the app usually calls this first.

Ask: "List my Hi, Moose projects."

### list_briefs

Lists the content briefs saved in the Library for a project, newest first, up to 50. Use it when you refer to a brief made earlier.

Ask: "Show the briefs saved for Acme."

### list_drafts

Lists the drafts saved in the Library for a project, newest first, up to 50.

Ask: "Which drafts do I have in Acme?"

### get_result

Picks up work started by another tool, by job id. Waits up to a minute for it to finish. The app calls this on its own; you only need it when the app says the work is still running and you want it to check again.

## Site coverage

### check_site_coverage

Checks the latest crawl of your site for pages that already cover one or more topics.

| Input | Required | Meaning |
|---|---|---|
| topics | yes | One to fifteen short phrases, such as "SBOM generation for Python" |
| parentTopic | no | The wider subject the topics belong to, used to judge partial coverage |

For each topic it answers **covered**, **partial**, **uncovered** or **unknown**, with the closest page URLs as evidence and the date of the crawl it checked. Unknown means the check could not run for that topic, not that the site lacks it.

Ask: "Does our site already cover SCA vs SAST?"

### find_site_pages

Lists every page in the latest crawl of your site that is related to a topic, for a content inventory or an audit of what already exists. Hi, Moose scores every indexed page against the topic, then a model checks each candidate and drops pages that only share a word with it.

| Input | Required | Meaning |
|---|---|---|
| topic | yes | A short phrase, such as "SBOM generation", up to 200 characters |
| limit | no | A shorter list, when you want only the closest pages. Without it you get every related page, up to 500. |
| urlContains | no | Only pages whose URL contains this text, for example "/learn/" |
| includePassages | no | Also return the passage of each page that best matched the topic. Makes the result much longer. Default false. |

Returns the related pages closest first, each with URL, title, similarity score, page type and dates, plus how many pages were checked, whether the list was cut, and the date of the crawl. Use `check_site_coverage` instead when the question is whether a topic is covered.

Ask: "List every page we have about SBOM generation."

## Content

### create_content_brief

Creates a search-informed content brief: objective, audience, rationale, keyword buckets, recommended structure and constraints, grounded in live search results, your site crawl, brand guidelines and Brand Truth.

| Input | Required | Meaning |
|---|---|---|
| topic | yes | The topic, question or working title, up to 400 characters |
| targetUrl | no | The page on your site the brief is for |
| templateType | no | The kind of content: "Blog post", "Landing page", "Comparison page", "Guide" |
| guidance | no | Requirements decided elsewhere: angle, must-include points, tone. Up to 4,000 characters. |
| opportunityId | no | The id of a row from `visibility_list_opportunities`. Hi, Moose on the host device looks the row up, adds its gap evidence to the brief and reads the pages the AI engines cited for it. |
| referenceUrls | no | Up to 6 page URLs the AI engines cited for this topic, usually the sources of that opportunity row. Hi, Moose reads each page in full and gives it to the brief as a reference source. Works on the host device and in the cloud. |

Returns the brief as text plus a brief id the draft tool uses. Saved in the Library. When the brief starts from an opportunity, its "Data used" list says how many of those cited pages were read, with word counts.

Ask: "Write a content brief for a guide to SBOM generation for Python teams."

### create_draft

Writes a publishable first draft from a brief, in your brand's voice, grounded in the brief, Brand Truth and brand guidelines, with internal links chosen from your site crawl and a polish pass.

| Input | Required | Meaning |
|---|---|---|
| briefId | one of the two | A brief made in Hi, Moose |
| brief | one of the two | A brief written elsewhere, as text, up to 60,000 characters |
| briefTitle | no | The working title, when passing a brief as text |
| templateType | no | The kind of content, when passing a brief as text |
| guidance | no | Extra requirements, up to 4,000 characters |

Returns the draft as text plus a draft id. Saved in the Library.

Ask: "Draft the article from that brief." or "Here is a brief I wrote, draft it for Acme: ..."

### refresh_content

Refreshes content you already have. Hi, Moose reads the current content, works out the search query it targets (or uses the one you give), runs the same live research as a content brief for that query, and compares the two: what still works, what reads as stale, facts to update, what ranking and cited pages cover that your content does not, and the questions searchers ask that it does not answer.

| Input | Required | Meaning |
|---|---|---|
| url | one of the three | The live page. Best, because the comparison then uses exactly what is published. |
| draftId | one of the three | A saved draft |
| content | one of the three | The current content as text, up to 60,000 characters |
| title | no | The title, when passing content as text |
| targetQuery | no | The question or search prompt the refreshed content should win, up to 200 characters. Without it Hi, Moose detects the main query from the content and names it in the result. |
| templateType | no | The kind of content, such as "Blog post" or "Landing page" |
| guidance | no | Requirements for the refresh: sections to keep, points to add, tone. Up to 4,000 characters. |

Returns two things, both saved in the Library: a refresh brief (the comparison, a change list, and a full content brief for the updated piece) and a revised draft that keeps the current structure, voice and links and applies the changes. Download the brief from the Library as PDF, Word or Markdown when you need to make the case for the refresh internally.

Ask: "Refresh https://acme.example/guides/sbom." or "This article is two years old, refresh it for 'SBOM generation tools': ..."

### create_featured_image

Creates a featured image for an article, 1200 by 630, in your saved image style when one is set.

| Input | Required | Meaning |
|---|---|---|
| draftId | one of the two | A draft made in Hi, Moose |
| title and summary | one of the two | The article title and a short summary, up to 6,000 characters, when there is no draft |
| styleIntent | no | A wish for this one image: mood, scene, colours. The saved style still applies. |

Returns the image, a link to the PNG and alt text written from the finished picture: it describes the image first and names the article's topic once, about 125 characters, in the article's language. The file is also saved on the host device.

Ask: "Make a featured image for that draft, evening light, no people."

### create_faqs

Writes frequently asked questions with answers for one piece of content, in your brand's voice, plus FAQPage schema markup ready to paste into the page. On paid accounts the questions are researched from real search behaviour first.

| Input | Required | Meaning |
|---|---|---|
| draftId | one of the two | A saved draft |
| url | one of the two | A published page on your site |
| guidance | no | Audience, questions that must appear, tone. Up to 4,000 characters. |

Ask: "Write FAQs for https://acme.example/guides/sbom."

### create_key_points

Writes the key points of one piece of content: short, quotable statements in your brand's voice that answer engines can lift.

| Input | Required | Meaning |
|---|---|---|
| draftId | one of the two | A saved draft |
| url | one of the two | A published page on your site |
| guidance | no | Audience, points that must appear, tone. Up to 4,000 characters. |

Ask: "Give me key points for the SBOM guide draft."

## Audits and links

### review_draft

Reviews a draft before you publish it and returns up to five findings, most important first. It is a quick editorial read for AEO, SEO and AI-sounding writing. The draft can come from anywhere: Google Docs, Word, your CMS or the chat. It works for a person asking in a chat and for an agent that fixes the draft on its own.

| Input | Required | Meaning |
|---|---|---|
| content | yes | The whole draft as text or Markdown, with its title, headings and links as written. Up to 300 KB, about 300,000 characters or 45,000 words. |
| targetQuery | no | The question or search the page should win, up to 200 characters. Without it Hi, Moose infers one from the draft and labels it inferred. |
| contentType | no | The kind of page, when you know it: `blog-post`, `glossary-post`, `comparison-page`, `product-page`, `landing-page`, `solutions-page`, `documentation`, `case-study` or `other`. Without it Hi, Moose detects the type from the draft. |
| metaDescription | no | The meta description written for the page, up to 1,000 characters. It is checked against the draft. |
| title | no | The title, when it is not the first heading of the draft |
| outline | no | Only for a draft sent in parts: the full list of its headings |

Hi, Moose first works out what kind of page the draft is and what its reader wants, then reviews it as that kind of page. A product, landing or solutions page is reviewed as a sales page: it is never told to add an FAQ, a summary box or more background. The result names the content type, whether it was given or detected, and how sure the detection is. When the detection is unsure, pass `contentType` and ask again.

Pass `contentType` whenever your workflow already knows it. These are the values:

| contentType | Use it for |
|---|---|
| `blog-post` | An article, guide or explainer. An article that compares two approaches or technologies is still a blog post. |
| `glossary-post` | A page whose job is to define one term |
| `comparison-page` | A sales page that sets your product against named competitors |
| `product-page` | A page about one product or one product feature |
| `landing-page` | A campaign, sign-up, download or event page built around one call to action |
| `solutions-page` | A use-case or industry page |
| `documentation` | Product documentation, a tutorial or a set-up guide |
| `case-study` | A customer story |
| `other` | Anything else, such as a press release |

It checks five things:

- whether the draft gives the reader of the target query what they came for
- whether the answers are easy to find and still correct when quoted on their own
- whether important claims are supported
- the title, the headings, the link text and the meta description when one is passed
- passages that say nothing specific or repeat an earlier point

It uses the project's Brand Truth, brand voice and brand guidelines when they are saved.

Only findings a careful editor would insist on are returned. A draft that needs nothing returns no findings, and that is a normal result. Before a finding is returned, Hi, Moose checks that the quoted passage is in the draft word for word, that the proposed text adds no number or link the draft does not contain, and, in a second read of the whole draft, that the problem is real and the fix does not change what the draft says. A finding that fails any of these is dropped.

Every finding has the same fields, so an agent can apply it without asking anyone:

| Field | Meaning |
|---|---|
| id | `F1`, `F2` and so on, most important first |
| severity | `must_fix` or `should_fix` |
| area | Which of the five checks it belongs to: `intent`, `answer`, `evidence`, `basics` or `writing` |
| section | The heading the passage sits under, or `Title`, `Opening` or `Meta description` |
| currentText | The exact passage, as it is in the draft. Empty when the finding is about something missing. |
| occurrences | How many times that passage appears in the draft. Above 1, use `section` to find the right one. |
| issue | What is wrong and what it costs the reader |
| action | `replace`, `delete`, `insert` or `add_information` |
| newText | The text to put in, for `replace` and `insert` |
| informationNeeded | For `add_information`: exactly what is missing and where it goes, such as the source of a figure |

Hi, Moose never makes up a source, a figure or an example to close a finding. It also never makes a draft worse: a claim without a source is flagged, never removed or softened. When the missing information cannot be found, the passage stays exactly as the writer wrote it.

It is a review, not a rewrite: you get findings, never a revised draft. There is no score, no live search and no competitor research. Use `run_aeo_audit` for those. The review is not saved in the Library.

#### For agent workflows

The result comes back twice: as readable text, and as structured JSON with a published output schema, so an agent or a script can rely on the field names. The schema is part of the tool list at `https://mcp.himoose.com/tools.json`.

Besides `findings`, the structured result carries:

| Field | Meaning |
|---|---|
| schemaVersion | The version of the result shape. Within one version, fields are only added, never removed or renamed. |
| contentType | The kind of page the draft was reviewed as |
| contentTypeSource | `given` when you passed it, `detected` when Hi, Moose worked it out |
| contentTypeConfidence | `high`, `medium` or `low`, for a detected type. On `low`, pass `contentType` and ask again. |
| searchIntent | What the reader wants: `informational`, `how-to`, `comparison`, `commercial`, `transactional` or `navigational` |
| targetQuery, targetQueryInferred | The query the draft was reviewed against, and whether Hi, Moose inferred it |
| summary | Two sentences: what the draft does well and what most needs fixing |
| findingCount, mustFixCount | How many findings came back, and how many of them are `must_fix` |
| received | What arrived: words, headings, first and last heading |
| brandContextUsed | Which of Brand Truth, brand voice and brand guidelines the review used |
| checks | How many candidate findings there were and how many were dropped before the result |

One finding looks like this:

```json
{
  "id": "F1",
  "severity": "must_fix",
  "area": "evidence",
  "section": "How fast is the fix?",
  "currentText": "Acme Scan finds the issue and, according to studies, teams fix it 80% faster.",
  "occurrences": 1,
  "issue": "The 80% figure has no source, baseline or method, so a reader cannot check it.",
  "action": "add_information",
  "newText": null,
  "informationNeeded": "The source of the 80% figure, what it was compared with and how it was measured. Add it right after this sentence."
}
```

To apply the findings to a draft:

1. Compare the `received` counts with the draft you sent. If they do not match, part of the draft did not arrive: send it again before changing anything.
2. Take the findings in order. Find `currentText` in the draft. It is the draft's own text as a reader sees it, so a backslash that Google Docs puts before characters such as `_` or `#` is not in it.
3. Do what `action` says:
    - `replace`: put `newText` in place of `currentText`.
    - `delete`: remove `currentText`.
    - `insert`: add `newText` right after `currentText`, or in the section named in `section` when `currentText` is empty.
    - `add_information`: look for what `informationNeeded` names in the sources you have, and add it where it says. When it cannot be found, leave the passage exactly as it is and report the finding as open, so a person can decide. Never remove or soften the claim.
4. Change nothing the findings do not name, and never make up a source, a figure or an example.

An empty `findings` list means the draft needs nothing on these checks. Leave it as it is.

A draft review runs on the host device. On managed plans it runs in Hi, Moose's cloud when no host device is online. A cloud review uses the Brand Truth and brand voice saved for the project, and not the brand guidelines, which stay on the host device. The result says which of the three it used.

The result starts with a "Received" line: the word count and the first and last heading of what arrived. Compare it with your draft to confirm the app sent all of it. A draft over the size limit is refused, never cut. The app then sends it in parts.

Marks left by Google Docs or Word, such as a backslash before some characters or an empty first row in a table, are ignored.

Ask: "Review this draft before I publish it: ..." or "Review my Google Doc 'SBOM guide' for the query 'SBOM generation tools'." or "Review this product page draft and apply the fixes: ..."

### technical_page_check

Checks the technical side of one page: whether search and AI crawlers can fetch it, whether it can be indexed, and what is wrong in its HTML. It works on a live page and on a preview or staging page before launch. The page does not have to belong to the project's site.

| Input | Required | Meaning |
|---|---|---|
| url | yes | The full address of the one page to check, starting with `https://`. Up to 2,000 characters. |
| oldUrl | no | The existing page this page replaces, for example the live page that a redesigned preview page will replace. The result then also compares the two pages. |

The page checks are fixed rules with no model involved, so the same page gives the same result. A page with nothing wrong returns no findings, and that is a normal result.

The result starts with two answers:

- **Can crawlers fetch the page?** One row each for Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot and Perplexity-User. Each row comes from the `robots.txt` rules for that crawler and from a fetch that carries its name.
- **Can the page be indexed?** Yes or no, with the exact reason: the status code, a `noindex` tag or header, `robots.txt`, or a canonical that points to another page.

A preview page that is blocked from search is reported as not indexable, because that is what a crawler sees. Set that finding aside when the block is on purpose.

It then checks:

- redirects and response time
- the canonical and the sitemap
- what exists only after JavaScript runs (text, headings, links, title, canonical, structured data), by comparing the HTML the server sends with the page loaded in a browser
- the title, meta description, sharing tags, language tag and viewport tag
- the H1 count, the heading order, structured data that does not parse, and placeholder text
- images: a missing alt attribute, file size, a file much larger than it is shown, missing width and height, a top image set to load late, and images that fail to load
- links: broken, redirecting, written out with a preview address, with no text, or working only with JavaScript
- page weight for AI fetchers: tokens in the raw HTML, tokens after conversion to text, and tokens before the main content starts

Every finding has the same fields:

| Field | Meaning |
|---|---|
| id | The rule that reported it, for example `h1_multiple` |
| severity | `problem` or `minor` |
| area | `crawlable`, `indexable`, `javascript`, `head_tags`, `structure`, `images`, `links`, `page_weight` or `old_page` |
| issue | What is wrong |
| where | The exact element, URL or value |
| why | What the problem costs |
| next | The step to take |
| examples | More places where the same problem appears |

The result also lists what was checked, what could not be checked and why, and the facts of the page: title, meta description, canonical, H1, word count, response time, redirects, whether the site has an `llms.txt` file, and the structured data types found. It comes back as readable text and as structured JSON with a published output schema, which is part of the tool list at `https://mcp.himoose.com/tools.json`.

#### Comparing with the page it replaces

With `oldUrl`, the result also lists what the old page has that the new page lost: title, meta description, H1, section headings, text length, internal links, structured data and canonical, and whether the path changed and needs a redirect.

When the check runs on a host device, it also says what the old page earns today, over the last 90 days:

- its Google clicks, impressions and average position, and the searches worth protecting, when Search Console is connected for the project
- how many stored AI answers cite it, and for which prompts, when the project has stored visibility results

A search is worth protecting at 10 or more clicks, or at an average position in the top 10 with 100 or more impressions. A prompt is worth protecting when the old page was cited in 3 or more of its stored answers and in at least 10% of them.

A model then compares the two pages and warns only where the new page no longer answers one of those searches or prompts, in any wording. A second model pass checks each warning against both pages. The numbers in a warning come from the data, never from the model. These warnings have the area `old_page` and an id that ends in `_at_risk`. No warnings is a normal result.

This part uses the [model for writing tasks](../hi-moose-mcp.md#model-for-writing-tasks) and counts against your plan's model usage. On a free managed plan it runs only when a local model is loaded on the host device. A check that runs in the cloud skips this part, and the result lists it as not checked.

#### Where it runs and its limits

A technical page check runs on the host device. When the project has no host device or the host is not online, it runs in Hi, Moose's cloud. This applies to every plan: free, paid and BYOK. A cloud run skips two image checks that need the desktop app (a file much larger than it is shown, and a top image set to load late) and the comparison with what the old page earns. The result names every check that was skipped.

Cloud runs are limited for each account: 5 a minute, and 20 a day on the free plan or 200 a day on paid plans. Runs on a host device are not counted. One run sends at most 1,000 requests for images and links, and at most 300 to any one site.

The fetches carry each crawler's name, but they come from Hi, Moose: from the host device, or from the cloud when no host device is online. A rule on the site that allows or blocks a crawler by its network address is therefore not visible to the check. An address that contains a user name or a password is refused. A page behind a password is reported as such, and the other checks then describe the password form.

The tool checks one page per call. It does not judge the writing, score the page or run live search. Use `review_draft` for the words and `run_aeo_audit` for the scored content audit. The result is not saved in the Library.

Ask: "Run a technical page check on https://preview.acme.example/pricing." or "Check https://preview.acme.example/pricing against the page it replaces, https://acme.example/pricing."

### run_aeo_audit

Runs an answer engine optimization audit on one piece of content: a score out of 100, category scores (structure, extractability, citation potential, trust signals, freshness, answer readiness and more), the issues found, and concrete changes with proposed text.

| Input | Required | Meaning |
|---|---|---|
| url | one of the three | A live page. Best, because technical checks such as AI crawler access and page dates run only on a live page. |
| draftId | one of the three | A saved draft |
| content | one of the three | The content as text, for a page that is not live yet. Up to 50,000 characters. |
| targetQuery | no | The question or search prompt the content should win, up to 200 characters. Without it Hi, Moose infers one. |

On paid accounts live search evidence is included.

Ask: "Audit https://acme.example/guides/sbom for the query 'SBOM generation tools'."

### find_internal_links

Plans internal links for one piece of content using the crawl of your own site. Returns two lists: pages this content should link out to, each with the anchor text to use, and existing pages that should add a link pointing to this content, each with the anchor text to use on that page. Pages already linked either way are left out.

| Input | Required | Meaning |
|---|---|---|
| url | one of the three | A page on your site, live |
| draftId | one of the three | A saved draft |
| content | one of the three | The content as text, up to 50,000 characters |
| title | no | The title, when passing content as text |

Results cover the pages crawled so far and name the crawl date. Pages published since the last crawl are not included.

Ask: "Plan internal links for the SBOM guide draft."

## AI search visibility

### visibility_check_topic

Answers "are we showing up in AI search for X" from the visibility results Hi, Moose has stored. Pass the question in your own words; Hi, Moose matches it to the tracked prompts, in any language.

| Input | Required | Meaning |
|---|---|---|
| question | yes | The topic or question, up to 400 characters |
| lookbackDays | no | How many days of stored results to read. Default 90. |
| engine | no | Only this engine, by name, such as "ChatGPT" |

Returns, per engine, whether the brand was mentioned or cited in the latest run and in an earlier run, the mention and citation rates over the window, a short excerpt from the latest answer where the brand appeared, the prompts matched, and other brands seen. Each excerpt carries an answer id for the next tool. Results cover the tracked prompts on the tracked engines only, never the whole of AI search. It reads stored results and never runs new checks.

Ask: "Are we showing up in AI search for SBOM generation?"

### visibility_get_answer

Fetches one stored answer by its answer id: the prompt, engine, date, whether the brand was mentioned or cited, the sources the engine listed, the scorer's notes, and the full answer text. The text is what the engine wrote at the time.

Ask: "Show me the full ChatGPT answer from that result."

### visibility_list_opportunities

Returns the ranked work queue Hi, Moose builds from stored visibility results, the same rows as the Opportunities tab. Each row names the exact gap, the one-sentence next step, the priority with its reasons, how consistently the gap held across runs, the effort, the status the team set, and an opportunity id.

| Input | Required | Meaning |
|---|---|---|
| lookbackDays | no | Days of stored results to read. Default 7, the same as the Opportunities tab. At most 90. |
| limit | no | Rows to return, best first. Default 10, at most 25. |
| action | no | Only one kind of row: `create-coverage`, `improve-page`, `earn-inclusion`, `correct-description` or `investigate-change` |
| priority | no | `high`, `medium` or `low` |
| includeClosed | no | Also return rows marked done, dismissed or snoozed. Default false. |
| opportunityId | no | An id from an earlier result. Returns the full evidence for that one row instead of the list. |

The five kinds of row: **create-coverage** (no page of yours answers a prompt competitors win), **improve-page** (a page of yours is cited or is the closest match but the brand is left out or ranked behind), **earn-inclusion** (a third-party page the engines cite names competitors but not you), **correct-description** (answers repeat a claim about the brand that needs checking) and **investigate-change** (the brand was named or cited before and is not any more).

Ask: "What should we work on for AI search this week?" then "Show me the evidence for the first one."

### get_gap_analysis

Compares your brand's AI search visibility with one tracked competitor over a period, from the answers Hi, Moose has stored. It is the same report as the Gap analysis button on a competitor row under Visibility, Competition. It reads stored results and never runs new checks.

| Input | Required | Meaning |
|---|---|---|
| competitor | yes | The competitor's name or domain. It must be one of the project's tracked competitors. |
| period | no | A start and end date, `from` and `to`, as YYYY-MM-DD. Defaults to the last 7 days, the period the Visibility screen opens with. |
| project | no | Optional when your account has one project. |

Returns share of voice for both brands, how often each is named in answers, mention share and citation share, share of voice by engine, the topics where the competitor is named more, the sources cited in answers that name the competitor and not you, and a prioritised list of action items. Each action item has a priority, the action, the reason with its evidence, a type (create a page, improve a page, get mentioned, or protect), the topic, the engines and the sources. These are the same columns as the Excel and CSV export in the app. Where Hi, Moose has a tool for the work, the action item also names it: a content brief for a new page, a content refresh for a page to rework, or FAQs or key points to add to a page. The result ends with a link that opens the report in Hi, Moose.

If the competitor is not tracked, no report is built. The tool returns the tracked competitors so the app can ask which one you meant. The report is part of paid plans, including paid plans where you bring your own OpenRouter key. On a free plan no report is built and the tool says so, with a link to the plans.

Ask: "How do we compare with Globex in AI search?"

## Visibility data for reports and dashboards

Three tools return the stored visibility data as structured JSON with a published output schema, so a Skill, a script or a dashboard can rely on the field names. They take the same filters as the Visibility screen in Hi, Moose. Every number covers the tracked prompts on the tracked engines on the days runs happened, never the whole of AI search.

### visibility_list_tracked

Lists what the project tracks and the exact values the other two tools accept as filters: every tracked prompt with its id, topics, engines and whether it is branded or non-branded; the topics and engines with prompt counts; the tracked competitors; the brand name, aliases and owned domains; the run schedule; and the span of stored answers (first and last day, answers stored, engines and topics seen). The app calls this first when you name a topic, engine, prompt, page or competitor.

Ask: "What do we track in AI search for Acme?"

### visibility_get_summary

Returns the numbers behind the Visibility dashboard for one date range.

| Input | Required | Meaning |
|---|---|---|
| from, to | no | The window as YYYY-MM-DD. Default: the last 30 days. At most 400 days. |
| lookbackDays | no | Window length when from is not given. Default 30. |
| topics, engines, prompts | no | Only these topics, engines or prompts, by the exact values from `visibility_list_tracked`. A plain engine name such as "ChatGPT" also matches its local-fetch variant. |
| promptType | no | `branded` (the prompt names the brand, an alias or an owned domain) or `non-branded` |
| pages | no | Only prompts whose answers cited one of these pages, then every engine for those prompts. Takes page URLs or bare domains such as `example.com`, your own or any other site |
| sentiment | no | `positive`, `mixed`, `neutral` or `negative`. Applies to answers where the brand was mentioned. |
| narrative | no | `aligned`, `partial` or `drifted`, the narrative verdict against the Brand Truth Profile |
| featureParity | no | `accurate`, `needs-review`, `inaccurate` or `not-applicable` |
| mentioned, cited | no | true or false, to keep only answers that mention or cite the brand, or only those that do not |
| competitor | no | Only answers that mention this competitor, by name |
| citationsList | no | For the `citations` block: `both` (default), `domains` or `pages`. Ask for one list alone to fit more rows in a result |
| citationsLimit | no | For the `citations` block: how many rows of each list to return per call, most cited first. Default 50, up to 150 |
| citationsOffset | no | For the `citations` block: skip this many domains and pages, to page through the full lists. Use the `nextOffset` of the previous call |
| minCitations | no | For the `citations` block: only domains and pages cited at least this many times in the window |
| citedDomains | no | For the `citations` block: exact counts for only these domains and the pages on them, however rarely they were cited |
| mergeEngineVariants | no | For the `citations` block: count an engine's local-fetch variant under the engine's plain name in the per-engine counts. Default true |
| sections | no | Which blocks to return: `totals` (always), `engines`, `topics`, `prompts`, `trend` (per day), `competitors` (share of voice, per engine and topic, pages competitors get cited from, prompts competitors win), `citations` (pages and domains the engines cite, own pages flagged), `mentions` (every brand named, with rank and sentiment). Default totals, engines and topics. |
| compare | no | true also returns the totals for the window of the same length immediately before |
| compareFrom, compareTo | no | A custom comparison window instead |

Each block carries the answer count, how many were unavailable, mentioned and cited counts, mention and cite rates, the average rank of the brand, and the sentiment, narrative and feature parity counts. Rates are fractions of answers; unavailable answers are left out of them.

Ask: "Give me the visibility summary for September with a comparison to August, by engine and topic." or "Share of voice against competitors for the SBOM topic, last 90 days."

### visibility_list_results

Lists the stored answers one row per prompt, engine and run, newest first, with the same filters as the summary.

| Input | Required | Meaning |
|---|---|---|
| from, to, lookbackDays, topics, engines, prompts, promptType, pages, sentiment, narrative, featureParity, mentioned, cited, competitor | no | The same filters as `visibility_get_summary` |
| fields | no | `compact` (default) or `full`. Full adds the scorer reasons, the sources the engine listed, every brand named with its rank and sentiment, and a short excerpt of the answer. |
| sort | no | `newest` (default) or `oldest` |
| pageSize | no | Rows per page. Default 50, at most 200. |
| cursor | no | The `nextCursor` from the previous page, with the same filters |

Each row carries the answer id, date, run id, engine, topic, prompt, branded or non-branded, whether the brand was mentioned and cited, its rank, the page cited, the sentiment, narrative and feature parity verdicts, and the competitors mentioned and cited. The answer id works with `visibility_get_answer` for the full text.

Ask: "List every answer from the last two weeks where a competitor was named and we were not, as a table." or "Export the Perplexity results for October to a spreadsheet."

The output schema of each tool is part of the tool list the server publishes at `https://mcp.himoose.com/tools.json`, so you can hand it to the assistant that writes your Skill or script.

## Google Search Console

Two tools read the Google Search performance data of the Search Console property connected to the project in Hi, Moose. Search Console must be connected on the project's host device, in Hi, Moose under **Connections**. See [Google Search Console](../google-search-console.md) for how to connect it. The host device asks Google for the data on each request, so the numbers are current. The result travels through the job record like every other tool's result, as described on the [security page](security.md). Nothing in Search Console is changed. Anyone on the team who can use Hi, Moose MCP for the project can read this data.

These are Google Search numbers, not AI search, so keep them apart from the visibility numbers. Both tools return structured JSON with a published output schema.

### search_console_get_status

Says whether Search Console is connected for the project on its host device. It takes the project and nothing else.

When Search Console is connected, it returns the property, today's date, the first day with data (about 16 months back), the last day whose numbers are final, and the allowed dimensions, search types, filter operators and sort fields. When it is not connected, it says what to do in Hi, Moose to connect it. It asks nothing of Google.

Ask: "Is Search Console connected for Acme?"

### search_console_query

Runs one search performance query. It takes the same fields as Google's Search Analytics API, plus three additions that run on the host device: comparison, sorting, and merging URLs that differ only by a `#` part.

| Input | Required | Meaning |
|---|---|---|
| startDate, endDate | yes | The window as YYYY-MM-DD |
| dimensions | no | How to group rows: `query`, `page`, `date`, `country`, `device`, `searchAppearance`. Leave out for totals only. `date` gives a daily trend. |
| searchType | no | `web` (default), `image`, `video`, `news`, `discover` or `googleNews` |
| dimensionFilterGroups | no | Filters in Google's shape: each filter has a dimension, an operator (`equals`, `notEquals`, `contains`, `notContains`, `includingRegex`, `excludingRegex`) and an expression of up to 4,096 characters. Every filter must match. Regex uses RE2 syntax. |
| aggregationType | no | `auto` (default), `byPage` or `byProperty` |
| dataState | no | `final` (default) or `all`, which includes recent days whose numbers still change |
| rowLimit | no | Rows to return. Default 100, up to 25,000. A result holds about 850 KB; when the rows do not fit they are cut and `nextStartRow` says where to continue. |
| startRow | no | Rows to skip, for paging |
| compare | no | true compares with the window of the same length just before |
| compareStartDate, compareEndDate | no | A custom comparison window instead |
| sortBy | no | `clicks` (default), `impressions`, `ctr`, `position`, and with a comparison `clicksChange`, `impressionsChange`, `ctrChange`, `positionChange` |
| sortDirection | no | `desc` (largest first, default) or `asc`. Default `asc` for position. |
| mergePageFragments | no | true adds rows such as /page#section into /page. Needs the page dimension. |

Returns the rows, each with its keys (one value per dimension), clicks, impressions, CTR as a fraction (0.042 is 4.2%) and average position (lower is better). With a comparison each row also carries the previous numbers, the change, and whether it appeared in both periods or only one, so a query that disappeared is still listed. The result also carries the totals from Google for the whole window and filters, the comparison totals and their change, how many rows were read, a `nextStartRow` for paging, and notes on any limit that applies to the result.

Good to know:

- Google leaves rare queries out of the rows to protect the people searching, so the rows add up to less than the totals. Use the totals for overall numbers.
- A day's numbers become final about three days later.
- Search Console keeps about 16 months of data.
- Sorting, comparison and merging read the first 25,000 rows Google returns for each period, which Google orders by most clicks first. The result says when Google had more rows than that and the most clicks any unread row can have.
- A comparison cannot be combined with the `date` dimension.
- When rows are grouped or filtered by page, Google counts each page shown in a search on its own, so the totals are higher than the totals for the whole property.
- Country values are three-letter codes such as `usa`. Device values are `DESKTOP`, `MOBILE` and `TABLET`.

Ask: "What were our top 20 Google queries last month for Acme?" or "Which queries lost the most clicks in the last 28 days compared with the 28 days before?"

The output schema of both tools is part of the tool list the server publishes at `https://mcp.himoose.com/tools.json`.

## Audio

### create_audio

Creates a "listen to this article" episode: a two-voice spoken conversation about the content, rendered as an MP3 and hosted by Hi, Moose, plus the HTML snippet for the embeddable player.

| Input | Required | Meaning |
|---|---|---|
| url | one of the three | A live page |
| draftId | one of the three | A saved draft |
| content and title | one of the three | The article as text, 1,200 to 200,000 characters, with its title |
| length | no | `short` (about 4 minutes), `standard` or `deep`. Default short. |
| hostVoice, guestVoice | no | Two different voices. Default Sulafat and Fenrir. |
| language | no | Narration language. Default: the language of the content. |
| focus | no | What the conversation should focus on, up to 500 characters |
| theme, layout, color, showTitle, customTitle, showTranscript, hideAttribution | no | The player look, see below |

The [audio settings page](https://himoose.com/hi-moose-mcp/audio/) lets you hear every voice, pick the length, language and player look, and copy a settings line to paste into the chat. While the episode renders the host device works on nothing else. If the result says the episode is still rendering, the next tool picks it up a few minutes later.

Ask: "Turn https://acme.example/guides/sbom into audio, short, with Zephyr and Charon."

### get_audio_embed

Returns the player snippet for an existing episode, with a new look when player fields are passed. The audio is not re-rendered. Also the way to pick up an episode that was still rendering.

| Input | Required | Meaning |
|---|---|---|
| audioId | yes | The id from the episode |
| theme | no | `dark`, `light` or `auto`. Default dark. |
| layout | no | `full` or `compact`. Default full. |
| color | no | Accent colour as hex, for example `#5688b0` |
| showTitle, customTitle | no | Show a title line, or set your own |
| showTranscript | no | Show the transcript button. Default true. |
| hideAttribution | no | Hide the "Audio by Hi, Moose" line. Paid plans only. |

Ask: "Give me the compact light player for that episode."

## What the tools cannot do

They cannot change settings or team members, change what Hi, Moose tracks, start visibility runs, change anything in Google Search Console, or delete anything. For dashboards and automation, use the [Hi, Moose API](../developer-api.md).
