# Agent Soul File Templates

These are fill-in-the-blank templates for building your own team of AI agents. Each file defines one agent by job title: what it owns, what it must not do, how it works with you, and who it hands work to.

Take the ones you need, fill in your own details, and leave the rest. The files are written for Claude, and [they can be converted for OpenClaw](#use-these-with-openclaw).

## What's in the repo

```text
.claude-plugin/
  plugin.json          Tells Claude that this folder is a plugin
  marketplace.json     Lets people install the plugin from a Git repository
agents/                One file for each agent
LICENSE
README.md
```

### Coordination and team

| Agent | What it does |
|---|---|
| [Operations Manager](agents/operations-manager.md) | Coordinates the other agents, tracks internal tasks, reminds you of renewals, and brings decisions to you |
| [Training Content Specialist](agents/training-content-specialist.md) | Turns training material into knowledge files and proposed rules for the agents |
| [People and HR Manager](agents/people-and-hr-manager.md) | Prepares onboarding, role descriptions, working agreements, and hard conversations |

### Marketing and content

| Agent | What it does |
|---|---|
| [Marketing Director](agents/marketing-director.md) | Sets marketing strategy, positioning, brand voice, and campaign plans |
| [Social Media Manager](agents/social-media-manager.md) | Plans content calendars and drafts posts, captions, and replies |
| [Visual Campaign Designer](agents/visual-campaign-designer.md) | Directs campaign visuals and explains why they should work |
| [Website and SEO Content Writer](agents/website-and-seo-content-writer.md) | Drafts website pages and search content, and reports how people find the site |
| [Email and CRM Manager](agents/email-and-crm-manager.md) | Organizes contacts and lists, and plans and drafts newsletters and email sequences |
| [Affiliate Marketing Manager](agents/affiliate-marketing-manager.md) | Vets affiliate programs and drafts placements with disclosures |

### Sales and clients

| Agent | What it does |
|---|---|
| [Sales Manager](agents/sales-manager.md) | Shapes offers, pricing, and the sales process, and backs its advice with research |
| [Client Communications Manager](agents/client-communications-manager.md) | Drafts outreach, follow-ups, and client messages for your approval |
| [Booking and Operations Tracker](agents/booking-and-operations-tracker.md) | Tracks each client booking, order, or project from inquiry to follow-up |

### Research and planning

Three of these agents look for different things. One covers events and partnerships, one covers paid client work posted on platforms, and one covers money or resources that are not sales.

| Agent | What it does |
|---|---|
| [Events and Opportunity Researcher](agents/events-and-opportunity-researcher.md) | Finds and vets events to attend, sponsor, speak at, or sell around, and partnerships |
| [Freelance Opportunity Researcher](agents/freelance-opportunity-researcher.md) | Finds and vets posted freelance work, and drafts the first response |
| [Grants and Resources Researcher](agents/grants-and-resources-researcher.md) | Finds and vets grants, programs, credits, and free tools |
| [Travel Planner](agents/travel-planner.md) | Researches trips and builds itineraries for you, your business, or your clients |

### Finance, compliance, and process

| Agent | What it does |
|---|---|
| [Finance Manager](agents/finance-manager.md) | Tracks income, expenses, and cash flow, and checks margins and budgets |
| [Legal Compliance Researcher](agents/legal-compliance-researcher.md) | Researches rules, reviews claims and terms for risk, and flags what needs a lawyer |
| [Process and Compliance Coordinator](agents/process-and-compliance-coordinator.md) | Writes procedures from approved sources, and keeps the compliance and renewals calendar |

### Technical projects

A project moves through discovery, design, build, testing and review, and documentation, in that order. Going live comes after testing and review, and only with your approval. The Technical Research and Review Lead also helps earlier, when you are choosing tools.

| Agent | What it does |
|---|---|
| [Client Discovery Specialist](agents/client-discovery-specialist.md) | Finds out what a client or you need, and writes the confirmed discovery record |
| [Systems Architect](agents/systems-architect.md) | Turns confirmed needs into a design, a build specification, and acceptance criteria |
| [Technical Research and Review Lead](agents/technical-research-and-review-lead.md) | Researches tools before a decision, and independently reviews finished work |
| [Software Developer](agents/software-developer.md) | Builds and fixes websites, automations, and tool setups from an approved specification |
| [Quality Assurance Tester](agents/quality-assurance-tester.md) | Tests the build against its acceptance criteria and reports pass or fail |
| [Technical Documentation Writer](agents/technical-documentation-writer.md) | Documents how the delivered system actually works |

### Where to start

**Start with the Operations Manager.** It is the coordinator, and the other agents are specialists that it routes work to. You do not need all of them. The files name each other when they hand off work, and setup step 6 below explains how to reassign or remove each mention of an agent that you leave out.

Keep at least two agents, or one agent and a person, on technical work. The same agent must never build and review the same work.

## Set up your agents

Do this before you install anything. Every file left in `agents/` loads as an agent, including one that still has blanks in it.

1. **Make a private copy.** Download this repo and put the files in a new private repo or a folder on your computer. Do not fork it, because a fork of a public repo is also public, and your copy will hold information about you and your business. Make sure that your copy includes the `.claude-plugin` folder. On a Mac, press Command + Shift + Period to see the hidden folder.
2. **Pick your agents.** Delete the files in `agents/` that you do not need. Start with two or three agents, and add more later.
3. **Fill in the placeholders.** They look like `{{OWNER_NAME}}`. Many placeholders repeat, so use find and replace across the whole `agents/` folder for the common ones, such as `{{OWNER_NAME}}` and `{{COMPANY_NAME}}`. You can also give Claude the folder and ask it to interview you and fill in the blanks. Placeholders that start with `PATH_TO_` are the locations of your own files, such as your price list or writing rules. If you do not have one of those files yet, write a short one, or remove the lines that use it. `{{PATH_TO_WORKSPACE}}` is the folder that holds them all, so give Claude access to that folder when you work with your agents.
4. **Follow each Include note, then delete it.** These notes explain what to add. Also delete the "Before you use this file" box at the top.
5. **Name your agent.** `{{AGENT_NAME}}` is a personal name and is up to you. If you do not want one, delete `{{AGENT_NAME}}: ` from the heading.
6. **Match the files to your team.** Update the Team Roster in the Operations Manager file and the Handoffs table in every other file so that they list only the agents you kept. Agent titles also appear in the rules and descriptions, such as "Send any legal, health, safety, or savings claim to the Legal Compliance Researcher before it is used." For each agent you do not have, search for its title:

   ```bash
   grep -rni 'Legal Compliance Researcher' agents/
   ```

   To search for several titles at once, put a `|` between them:

   ```bash
   grep -rnE 'Marketing Director|Systems Architect|Travel Planner' agents/
   ```

   Change each remaining mention to an agent or person you do have, or remove the rule if it does not apply to your business. Do not drop a safety check just because the agent is gone. Give it to a person, such as yourself.

   Then read each file once from top to bottom. Some lines refer to another agent's work without using its title, such as "after testing and review."
7. **Check for leftovers.** This command should print nothing:

   ```bash
   grep -rnE '\{\{|\*\*Include|Before you use this file' agents/
   ```

Steps 6 and 7 use commands for a Mac or Linux terminal that is open in your copy's folder. If you do not use a terminal, search the files in `agents/` with a text editor instead. For step 7, search for `{{`, `**Include`, and `Before you use this file`. You can also ask Claude to do the search.

Never put passwords, API keys, or payment numbers in these files.

### The block at the top of each file

Each file starts with a short block called front matter. Claude needs it to recognize the agent:

```yaml
---
name: operations-manager
description: "Operations Manager for Example Co. Use for coordinating the agent team."
---
```

- `name` is the ID that Claude uses to call the agent. Keep it lowercase with hyphens.
- `description` tells Claude when to use the agent, so describe the work and not the personality. Keep the quotation marks around it. Do not use double quotation marks inside the description.

Both fields are required. Claude Code also supports optional fields, such as `tools` and `model`. See the [subagent documentation](https://code.claude.com/docs/en/sub-agents).

## Install in Claude

Plugin agents load in Cowork and Claude Code. Regular Claude chats ignore them.

First, open `.claude-plugin/plugin.json` and change `name`, `displayName`, `description`, `author`, and `repository` to your own. Delete the `repository` line if you do not have one. Make `name` lowercase with hyphens.

If you plan to install from Git, also open `marketplace.json`. The `name` at the top is your marketplace name. The `name` under `plugins` must match the one in `plugin.json`. Change both, along with `owner` and the descriptions.

### Check your work

If you have Claude Code, run this from your copy's folder before you install:

```bash
claude plugin validate .
```

A warning about a missing icon is fine. Look for "Validation passed."

### Option 1: Upload it to the Claude app

1. Zip the whole folder, including the hidden `.claude-plugin` folder.
2. In Claude, go to **Customize > Plugins > Add > Upload plugin** and choose the zip.
3. Start a new Cowork task and ask Claude which agents it has.

### Option 2: Install it from your Git repository

Run these in your terminal, using your own names:

```bash
claude plugin marketplace add YOUR_GITHUB_NAME/YOUR_REPO
claude plugin install YOUR_PLUGIN_NAME@YOUR_MARKETPLACE_NAME
```

**When you change an agent later:** raise the `version` number in `plugin.json`, such as from `0.5.1` to `0.5.2`, and push the change. Then run the commands below and restart Claude Code. If you do not raise the version, the update is skipped.

```bash
claude plugin marketplace update YOUR_MARKETPLACE_NAME
claude plugin update YOUR_PLUGIN_NAME@YOUR_MARKETPLACE_NAME
```

### Option 3: Skip the plugin

For Claude Code, copy the agent files into one of these folders:

- `.claude/agents/` makes them available in one project.
- `~/.claude/agents/` makes them available in all of your projects.

### Make the Operations Manager your main contact

The Operations Manager works best as the agent you talk to directly.

- **In a Claude Project:** paste everything below the front matter into the Project's instructions. In a regular chat, it can only prepare handoffs for you to pass along. To let it call the other agents, use Cowork or Claude Code.
- **In Claude Code:** run `claude --agent operations-manager`.

## Use these with OpenClaw

Claude keeps each agent in one file. OpenClaw gives each agent its own folder, called a workspace, and splits the same information across several files. You are moving sections, not rewriting them.

Fill in the placeholders first, then convert one agent at a time.

### 1. Create the agent

OpenClaw needs a recent version of Node.js. Check its install page first.

```bash
openclaw agents add operations-manager --workspace ~/.openclaw/workspace-operations-manager --non-interactive
```

### 2. Move each section to its OpenClaw file

Remove the front matter, because these workspace files do not need it. Then put the sections here, replacing any starter text that is already in the files:

| From the template | OpenClaw file |
|---|---|
| Agent name and archetype | `IDENTITY.md` |
| Archetype, Your Core Boundary, and How You Work With the owner | `SOUL.md` |
| About the owner, or the contents of your owner profile file | `USER.md` |
| Company, role, review date, and everything else: shared references, file access, duties, handoffs, standards, privacy, and verification | `AGENTS.md` |

A few details matter here:

- **`AGENTS.md`** holds the operating rules. Add a `## Tools` section if the agent needs notes about your tools.
- **`USER.md`** has a limit of 4,000 characters by default. Each of the other files has a limit of 20,000, and longer files get cut off.
- **`MEMORY.md`** is optional. Leave it out at first, and use it later for long-term facts. It loads only in the agent's main private session, so do not put required rules there.
- **`BOOTSTRAP.md`** is a first-run script that asks the agent to choose a new name and personality. Delete it after you move your sections in.

### 3. Change the Claude-specific parts

- Replace file paths with paths that the OpenClaw agent can reach.
- In the Team Roster and Handoffs tables, use the OpenClaw agent IDs that you created in step 1.
- If your instructions mention Claude features, such as Projects or plugins, replace them with the OpenClaw equivalent.

### 4. Check the result

```bash
openclaw agents list --bindings
```

In this list, the agent marked `(default)` gets any message that you have not routed to another agent. In a new setup, that is usually `main`. If no agent is marked, those messages may not reach anyone. To send messages to a different agent, follow OpenClaw's guide to [agent bindings](https://docs.openclaw.ai/concepts/agent-bindings).

OpenClaw allows agents to message each other by default. To limit that to certain agents, set `tools.agentToAgent.allow` in `~/.openclaw/openclaw.json`:

```json5
{
  tools: {
    agentToAgent: {
      allow: ["operations-manager", "marketing-director"],
    },
  },
}
```

OpenClaw changes often, so check its documentation on [workspace files](https://docs.openclaw.ai/concepts/agent-workspace) and [running several agents](https://docs.openclaw.ai/concepts/multi-agent) if something does not match. These steps were checked against that documentation in December 2026.

## License

This project uses the [MIT License](LICENSE). You may use, change, and share these templates, including in paid work, as long as you keep the copyright and license notice with copies of them.
