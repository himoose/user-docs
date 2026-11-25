# Technical Page Check

## What this helps you do

A technical page check looks at the technical side of one page: whether search and AI crawlers can fetch it, whether it can be indexed, and what is wrong in its HTML. It works on a live page and on a preview or staging page before launch, so you can find the problems in a redesigned page before it replaces the live one.

The page checks are fixed rules with no model involved, so the same page gives the same result. A page with nothing wrong gives an empty list, and that is a normal result. The check is available on every plan, including free.

It does not judge the writing or score the page. Use an [AEO audit](aeo-audits.md) for the scored content audit.

## Running a check

1. Open the **Tools** menu and pick **Technical page check**, or ask for it in chat, for example "Check this page for technical problems".
2. Enter the **Page address**. One check covers one page. A preview or staging address works when it needs no password.
3. If this page replaces an existing one, also enter the **Old page address**. This field is optional.
4. Click **Check this page**. A check takes one to three minutes.

Pick a project before you start. The page does not have to belong to the project's site.

## What the result shows

The result starts with two answers:

- **Can crawlers fetch this page?** Yes, partly or no. The **Crawlers** section lists Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot and Perplexity-User. Each line comes from the `robots.txt` rules for that crawler and from a fetch that carries its name.
- **Can this page be indexed?** Yes or no, with the exact reason: the status code, a `noindex` tag or header, `robots.txt`, or a canonical that points to another page.

The findings follow, split into **Problems** and **Minor**. Each finding names what is wrong and has three lines: **Where** (the exact element, URL or value), **Why it matters** and **Next** (the step to take).

The check covers:

- redirects and response time
- the canonical and the sitemap
- what exists only after JavaScript runs (text, headings, links, title, canonical, structured data), by comparing the HTML the server sends with the page loaded in a browser
- the title, meta description, sharing tags, language tag and viewport tag
- the H1 count, the heading order, structured data that does not parse, and placeholder text
- images: a missing alt attribute, file size, a file much larger than it is shown, missing width and height, a top image set to load late, and images that fail to load
- links: broken, redirecting, written out with a preview address, with no text, or working only with JavaScript

After the findings, the result shows:

- **Page weight**: the size of the HTML, its tokens as raw HTML, the tokens of the page text after conversion, and the tokens before the main content starts. Token counts are estimates.
- **What was checked**: how many images and links were checked, whether the HTML was compared with the page after JavaScript runs, whether the site has an `llms.txt` file, and the structured data types on the page.
- **Not checked**: any check that could not run, with the reason.

A preview page that is blocked from search is reported as not indexable, because that is what a crawler sees. Set that finding aside when the block is on purpose.

The result stays in the chat. It is not saved in your [Library](../library/overview.md).

## Comparing with the page it replaces

With an old page address, the result adds **Compared with the old page**: what the old page has that the new page lost. It covers the title, meta description, H1, section headings, text length, internal links, structured data and canonical, and whether the path changed and needs a redirect.

In the desktop app, the result also adds **What the old page earns today**, for the last 90 days:

- its Google clicks, impressions and average position, and the searches worth protecting, when [Google Search Console](../integrations/google-search-console.md) is connected for the project
- how many stored AI answers cite it, and for which prompts, when the project has stored [visibility](../visibility/overview.md) results

A search is worth protecting at 10 or more clicks, or at an average position in the top 10 with 100 or more impressions. A prompt is worth protecting when the old page was cited in 3 or more of its stored answers and in at least 10% of them.

A model then compares the two pages. Under **At risk on the new page** it warns only where the new page no longer answers one of those searches or prompts, in any wording. A second model pass checks each warning against both pages, and the numbers in a warning come from the data, never from the model. No warnings is a normal result.

This part uses the [model for writing tasks](../integrations/hi-moose-mcp.md#model-for-writing-tasks) and counts against your plan's model usage. On a free managed plan it runs only when a [local model](../getting-started/settings.md#local-model) is loaded.

## Where it runs

- **In the desktop app**, the check runs on your computer. There is no limit on the number of runs.
- **In the web app**, the check runs in Hi, Moose's cloud. A cloud run skips two image checks (a file much larger than it is shown, and a top image set to load late) and the part about what the old page earns. The result lists them under **Not checked**. Cloud runs are limited for each account: 5 a minute, and 20 a day on the free plan or 200 a day on paid plans.

The fetches carry each crawler's name, but they come from Hi, Moose. A rule on the site that allows or blocks a crawler by its network address is therefore not visible to the check. A page behind a password is reported as such, and the other checks then describe the password form.

## From Claude, ChatGPT and other MCP apps

The same check is available to a connected app as the `technical_page_check` tool. The [tool reference](../integrations/hi-moose-mcp/tools.md#technical_page_check) lists its inputs and the fields of the result.
