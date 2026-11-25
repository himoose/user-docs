# Hi, Moose MCP

## What this helps you do

Overview, tool list and questions and answers: [himoose.com/hi-moose-mcp](https://himoose.com/hi-moose-mcp/). This page is the setup guide. The [tool reference](hi-moose-mcp/tools.md) describes every tool with what it takes and what comes back, and [troubleshooting](hi-moose-mcp/troubleshooting.md) covers the host device, waiting jobs and connection problems. [Security and data handling](hi-moose-mcp/security.md) answers the questions a security review asks before a team connects.

Hi, Moose MCP lets the AI apps you already work in use Hi, Moose. Add it as an MCP connector in Claude, ChatGPT, or any other app that supports MCP with sign-in, sign in with your Hi, Moose account, and ask for Hi, Moose work from inside that app. MCP (Model Context Protocol) is the standard these apps use to connect to outside tools.

The work runs on one of your own devices, the **host device**, where Hi, Moose stays open and signed in. Results come back to the app and are saved in your [Library](../library/overview.md).

## What a connected app can do

With the current tools, a connected app can:

- List your Hi, Moose projects
- List the briefs and drafts saved in your Library
- Check whether your site already covers a topic, with the pages that cover it and the date of the crawl it checked
- Create a content brief
- Write a draft from a brief
- Refresh content you already have: compare a live page, a saved draft or pasted text with the current search results, and get a refresh brief with the gaps and a revised draft
- Create a featured image, with alt text for the page
- Write FAQs with FAQPage schema for a saved draft or a page on your site
- Write key points for a saved draft or a page on your site
- Review a draft written anywhere before it is published: up to five checked findings, each with the exact passage and the fix, in a fixed shape a person can read or an agent can apply
- Check the technical side of one page, live or on a preview site before launch: whether search and AI crawlers can fetch it, whether it can be indexed, and what is wrong in its HTML, with a comparison against the page it replaces on request
- Run an AEO audit on a live page, a saved draft or pasted content, with scores, issues and proposed fixes
- Plan internal links for a page, a saved draft or pasted content: which crawled pages it should link to, with the anchor text, and which pages should link back to it
- Answer "are we showing up in AI search for this topic" from the stored visibility results: per engine, whether your brand was mentioned or cited in the latest run and earlier, with a short excerpt from the latest answer
- Read the full text of one stored AI search answer
- List the opportunities worth working on, the same ranked rows as the Opportunities tab: the exact gap, the next step, the priority and the evidence, with the full detail for any one row on request
- Read the Google Search performance data of the Search Console property connected to the project: clicks, impressions, click-through rate and average position, by query, page, date, country or device, with a comparison to an earlier period on request
- Turn a live page, a saved draft or pasted text into a "listen to this article" audio episode, with the embeddable player snippet for the page; voices, length, language and the player look can be picked on the [audio settings page](https://himoose.com/hi-moose-mcp/audio/) and pasted back into the chat as one settings line
- Restyle the player of an existing audio episode without re-rendering the audio
- Pick up finished work

It cannot change settings or team members, and it cannot delete anything. More tools are on the way.

## Before you start

1. Open Hi, Moose on the device that should run the work, and sign in.
2. Go to **Settings → Hi, Moose MCP** and pick that device as the host device for the project. Only the account owner can choose the host device.
3. Copy the server address shown there:

```text
https://mcp.himoose.com/mcp
```

### Model for writing tasks

Under **Settings → Hi, Moose MCP** the account owner also picks the **model for writing tasks**: the model that writes the briefs, drafts, FAQs, key points, content refreshes and AEO audits an MCP app asks for. Featured images use the image model. The default is Claude Sonnet 5.5. The list matches the chat model picker, with models outside your plan greyed out; if a saved model later leaves your plan, writing tasks fall back to the default until you pick another. Team members see which model is in use but cannot change it. A technical page check uses this model for one part only: the comparison with what the old page earns in Google search and AI answers.

## Connect in Claude

This section is for Claude.ai in the browser and the Claude desktop app. Claude Code, the terminal tool, has its own section below.

1. Open **Settings → Connectors** (also reachable at claude.ai/customize/connectors).
2. Choose **Add custom connector**. Enter a name that will show in your connectors list, for example `Hi, Moose`, paste the server address, and click **Continue**.

    ```text
    https://mcp.himoose.com/mcp
    ```

    ![Claude's Add custom connector dialog with the name Hi, Moose and the server address filled in](../assets/images/connect-hi-moose-mcp-to-claude.webp)

3. Keep the settings Claude detects on the next screen: **Sign in now** under Authentication and **Use Claude's published identity** under OAuth client. Add no request headers. Under Advanced, leave Transport on automatic; the server uses streamable HTTP. Click **Add**.

4. Click **Connect** next to Hi, Moose MCP. A Hi, Moose page opens, shows what the app will be able to do, and asks you to sign in with your Hi, Moose account.
5. Start a new chat and ask, for example, "List my Hi, Moose projects".

On Team and Enterprise plans an owner adds the connector for the organization first, then each member connects.

## Connect in Claude Code

Claude Code is Anthropic's command-line tool for developers. If you work in Claude.ai or the Claude desktop app instead, use the section above. Run this in a terminal:

```text
claude mcp add --transport http himoose https://mcp.himoose.com/mcp
```

Then run `/mcp` inside Claude Code and follow the sign-in.

## Connect in ChatGPT

ChatGPT supports custom MCP servers on its paid plans. Menu names change from time to time; this is the current path.

1. Open **Settings → Apps** (called **Connectors** in some versions). On Business and Enterprise workspaces an owner may need to allow custom connectors first.
2. Choose **Add**, then **Create custom MCP server**. Older versions show **Create MCP app** instead and may need **Developer mode** turned on under Advanced settings first.
3. Paste the server address, choose **OAuth** as the authentication, and save.

    ```text
    https://mcp.himoose.com/mcp
    ```

4. Sign in with your Hi, Moose account on the page that opens.
5. In a chat, turn the connector on for that conversation and ask for Hi, Moose work.

## Other apps

Any app that can add a remote MCP server with OAuth sign-in works the same way: add the server address, sign in with your Hi, Moose account, and use it from there.

```text
https://mcp.himoose.com/mcp
```

## Skills for Claude and ChatGPT

Hi, Moose publishes free, open source skills for answer engine optimization (AEO), also called GEO or AI SEO, on GitHub: [himoose/aeo-skills](https://github.com/himoose/aeo-skills) (MIT license). A skill is a folder of instructions your AI app follows for one kind of task; these use the open [Agent Skills](https://agentskills.io) format.

There are three skills, and all of them work through Hi, Moose MCP:

- `ai-visibility` reads the AI search results Hi, Moose has already stored. It never runs new checks, changes settings or publishes anything. Ask, for example:
    - "Build my AI search visibility dashboard." This is the default: an interactive dashboard on one HTML page. Pick 7, 30 or 90 days or your own dates, filter by AI engine, hover over a chart for the numbers, see your tracked brand against competitors and the answers that left your brand out, and work through a to-do list with **Open in Hi, Moose** buttons. Charts save as PNG, the numbers as CSV and the page as PDF.
    - "Write my AI search visibility report as text for an email." You get a short written report.
    - "What should I work on this week to show up more in AI search?" You get your open fixes as a ranked to-do list.
- `weekly-content-plan` reads your Opportunities list, keeps the writing work, groups it by topic, checks your site and your saved briefs so nothing is written twice, and picks the top three pieces for the week with the evidence behind each. On request it makes a researched brief for each one. Ask "What should I write this week?"
- `publish-ready-draft` takes one opportunity or topic all the way to a finished article: the brief, the draft in your brand's voice, the AEO audit with its text fixes applied, internal links from your site crawl, key points and FAQs with schema markup, and the featured image. Ask "Write the article for opportunity 3 and get it ready to publish." For a page that already exists it refreshes the page instead of writing a new one.

The skills work on every plan. Sentiment, narrative and feature accuracy scores are part of paid plans; mentions, citations, rank and competitors work on every plan. Briefs use live search research, which free plans get once a day. As with every Hi, Moose MCP tool, keep Hi, Moose open on the host device while you ask.

### Add the skill in Claude.ai or the Claude desktop app

1. On the [GitHub page](https://github.com/himoose/aeo-skills), click **Code → Download ZIP** and unzip the file.
2. Open the `skills` folder and zip the skill folder you want on its own, for example `ai-visibility`, so you have `ai-visibility.zip` with the `ai-visibility` folder inside it. Repeat for each skill you want.
3. In Claude, go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and choose the ZIP.
4. Make sure **code execution** is turned on in Claude's settings; skills need it.
5. Start a new chat, check that the Hi, Moose connector is turned on for it, and ask.

### Add the skill in Claude Code

The repository is also a Claude Code plugin. One install adds all three skills and the Hi, Moose connector:

```text
/plugin marketplace add himoose/aeo-skills
/plugin install himoose@himoose
```

Then run `/mcp`, choose `plugin:himoose:himoose` and **Authenticate** to sign in. If you already added Hi, Moose with `claude mcp add` as shown above, the same tools appear twice; remove one of them in `/mcp`. Ask in plain words, or run `/himoose:ai-visibility`, `/himoose:weekly-content-plan` or `/himoose:publish-ready-draft`.

### Add the skill in ChatGPT

Skills are available on some ChatGPT plans only; OpenAI lists Business, Enterprise, Healthcare and Edu workspaces ([Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)).

1. Connect Hi, Moose MCP in ChatGPT as described above.
2. Add each skill folder you want from the GitHub repository as a skill, for example `skills/ai-visibility`, following OpenAI's instructions for your workspace.
3. In a chat, type `@` to pick the skill, or just ask.

## How a request runs

1. The app sends your request to Hi, Moose MCP.
2. Hi, Moose MCP hands it to the host device, which runs the work with the project's crawl, Brand Truth and research.
3. The result goes back to the app and is saved in your Library.

A brief, draft, image, FAQ set or key points list takes one to three minutes, a draft review one to two, a technical page check one to three, an AEO audit two to four, and a content refresh three to six. A visibility question answers in a few seconds, and the opportunities list in under a minute. If the app says the work is still running, ask it to check again; it picks the result up when it is ready.

On managed plans, briefs, drafts, FAQs, key points, featured images, AEO audits and draft reviews run in Hi, Moose's cloud when the project has no host device or the host is not online. A cloud run uses the Brand Truth and brand voice saved for the project. It cannot read the site crawl or the brand guidelines, which stay on the host device. For every other tool, and on BYOK plans, the app gets a message saying the host device is off or signed out. A technical page check is the one exception: it runs in the cloud on every plan, BYOK plans included, with a limit on cloud runs for each account.

Jobs that run on the host device run as the account signed in there, so the Library they read and write is that account's Library. The **Recent agent jobs** table in Settings shows what was asked, by which app, and whether it finished.

## Disconnecting an app

Go to **Settings → Hi, Moose MCP**. The **Connected apps** table lists every app signed in to your account. **Revoke** signs that app out. It can take up to a minute to take effect, and the app can connect again later. Access also expires on its own after 30 days without use.
