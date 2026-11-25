# Troubleshooting

What to do when Hi, Moose MCP does not answer the way you expect. Most problems come down to the host device: the computer where Hi, Moose stays open and does the work.

## "The host device for this project has not checked in"

The computer picked as the host device is off, asleep, offline, or Hi, Moose is closed or signed out there.

1. Open Hi, Moose on that computer and sign in.
2. Wait a minute and ask again. The host checks in every few minutes while Hi, Moose is open.
3. If the computer is gone for good, pick another one under **Settings → Hi, Moose MCP**. Only the account owner can change the host device.

Jobs wait up to 15 minutes for the host device. After that they expire and the app gets a message saying so; ask again once the host is back.

## "This project has no host device"

Nobody has chosen a host device for the project yet. Open Hi, Moose on the computer that should do the work, go to **Settings → Hi, Moose MCP**, and pick it. Each project has its own host device, so a new project needs one chosen too.

## The app says the work is still running

Briefs, drafts, audits and audio take minutes, and some apps stop waiting before the work is done. Ask the app to check again; it picks the result up with the job id it was given. The work is also saved in your [Library](../../library/overview.md) in Hi, Moose, so nothing is lost if the chat moves on.

Audio takes longest: about 5 minutes for a short episode, 9 for standard and 15 for deep. The host device runs several jobs at once: lists, coverage checks and visibility questions answer while a draft or an audio episode is still being made, and writing jobs run a few at a time. A visibility run started on the device is the one job that runs alone.

## "This version of Hi, Moose cannot run ... yet"

The host device runs an older version of Hi, Moose than the tool needs. Update Hi, Moose on the host device and ask again. A draft review (`review_draft`) needs version 0.9.240 or newer. A technical page check (`technical_page_check`) needs version 0.9.246 or newer, and its comparison with what the old page earns needs version 0.9.251 or newer.

## Unexpected results from a technical page check

- **A preview page is reported as not indexable.** Preview and staging sites are usually blocked from search on purpose. The check reports what a crawler sees. Set the finding aside if the block is meant to be there, and check the page again after launch.
- **The comparison with what the old page earns is missing.** That part needs the old page's address, a host device that is online, and either Search Console connected for the project or stored visibility results. A check that ran in the cloud skips it. The "Not checked" list in the result gives the reason.
- **The app says the limit for technical page checks in the cloud is reached.** Cloud runs are limited to 5 a minute for each account, and to 20 a day on the free plan or 200 a day on paid plans. Runs on a host device are not counted, so open Hi, Moose on the host device and ask again.
- **A crawler is shown as blocked, but your firewall allows it.** The check sends its requests from Hi, Moose under the crawler's name. A firewall that checks the crawler's network address can refuse these requests and still let the real crawler in.

## The app picked the wrong project

Tools take the project by name. Say it in the request, for example "for the Acme project", or ask the app to list the projects first and then pick. If two projects have similar names, use the one shown in Hi, Moose exactly.

## The job ran, but it is not in Recent agent jobs

The **Recent agent jobs** table lists jobs for the project that is open in Hi, Moose, for the account signed in there. Two things to check:

- **Which account the app is connected with.** A connected app works on the projects of the account that signed in to it. Two accounts or teams can each have a project with the same name, and the app only reaches the one its own account can see. Ask the app to list the projects: the list shows each project with its id and whether it has a host device.
- **Where the job ran.** On managed plans, when the project has no host device or the host is not online, some tools run in Hi, Moose's cloud. The job still appears in the Recent agent jobs table of that project, but it did not run on a host device.

## The connector will not connect

- **The sign-in page never opens.** Check the server address is `https://mcp.himoose.com/mcp`, with no trailing characters, and that the app is using OAuth, not an API key.
- **The sign-in code expired.** The code is good for two minutes. Start the connection again from the app.
- **Claude Team or Enterprise.** An owner has to add the connector for the organization before members can connect.
- **ChatGPT.** Custom MCP servers need a paid plan, and on Business and Enterprise workspaces an owner may need to allow custom connectors or turn on Developer mode first. Menu names change; see [Connect in ChatGPT](../hi-moose-mcp.md#connect-in-chatgpt).

## The app was connected and now is not

Access expires on its own after 30 days without use, and the account owner can revoke an app under **Settings → Hi, Moose MCP**. Connect again from the app.

## Results look out of date

- **Site coverage and internal links** read the latest crawl of your site and name its date. Pages published since then are not included. Run a crawl in Hi, Moose and ask again.
- **Visibility and opportunities** read stored results only and never run new checks. They cover the tracked prompts on the tracked engines over the window named in the answer. To see a new topic, add a prompt for it on the Visibility screen and let a run happen.

## Something ran that you did not expect

The **Recent agent jobs** table under **Settings → Hi, Moose MCP** lists the most recent jobs: what was asked, by which app, when, and whether it finished. Jobs run as the account signed in on the host device, so a connected app can only read and write that account's Library.

## Still stuck

Write to support with the project name, which app you were using, roughly when it happened, and what the app said. The agent jobs table helps too.
