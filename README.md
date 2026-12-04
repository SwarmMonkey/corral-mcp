<p align="center"><img src="logo.png" width="96" alt="Corral logo"></p>

# Corral MCP server

AI usage analytics for teams. One remote MCP server that logs every finished AI task, across every model and agent, so a team can see how it really uses AI.

**Website:** [withcorral.com](https://withcorral.com) · **Setup guide:** [withcorral.com/mcp](https://withcorral.com/mcp) · **Privacy:** [withcorral.com/privacy](https://withcorral.com/privacy)

Corral is a hosted service. This repository holds the setup instructions and the registry manifest (`server.json`). The server itself is not open source and there is nothing to install.

MCP server URL:

```
https://mcp.withcorral.com/mcp
```

- **Transport:** Streamable HTTP (remote). Nothing to install.
- **Sign-in:** OAuth 2.1 with PKCE. The person types their email and a six-digit code. No password, no API key.
- **Server name:** `corral`
- **Registry name:** `com.withcorral/corral`
- **Tools:** 7
- **Price:** Free for one person. Teams from $30 a month. [Pricing](https://withcorral.com/#pricing)
- **Guide for AI agents:** [mcp.withcorral.com/install](https://mcp.withcorral.com/install) (plain text)

## What it does

Corral gives a team one place to see its AI use. Each person adds the server to the AI apps they already use. When an agent finishes a task it calls `corral_log` once. The record lands on the person's own dashboard and, if they joined a team, on the team dashboard.

The team lead and every member then see who is using AI, which agents and models, tokens and estimated cost by person and project. With full detail switched on they also see the work itself: the request, the answer and the code.

## Add it to your AI app

The fastest way from a coding agent is to ask it. Paste this and it adds the server and starts the sign-in for you.

Paste into your agent:

```
Install the Corral MCP server from https://mcp.withcorral.com/install and sign me in.
```

### Claude Code

Run this in your terminal. Add `--scope user` to use it in every project, not just the current folder.

Terminal:

```
claude mcp add --transport http corral https://mcp.withcorral.com/mcp
```

Start Claude Code, type `/mcp`, pick **corral** and choose to authenticate.

### Cursor

Add this to `~/.cursor/mcp.json`. If the file already lists other servers, add the `corral` entry beside them.

~/.cursor/mcp.json:

```
{
  "mcpServers": {
    "corral": { "url": "https://mcp.withcorral.com/mcp" }
  }
}
```

Open Cursor Settings and go to the MCP section. Corral shows as needing sign-in. Press it.

### VS Code and GitHub Copilot

Create `.vscode/mcp.json` in your project.

.vscode/mcp.json:

```
{
  "servers": {
    "corral": { "type": "http", "url": "https://mcp.withcorral.com/mcp" }
  }
}
```

VS Code shows a Start action above the server entry. Press it and allow the sign-in. Copilot in agent mode then uses it.

### Codex

Terminal:

```
codex mcp add corral --url https://mcp.withcorral.com/mcp
```

Or add it to `~/.codex/config.toml` yourself.

~/.codex/config.toml:

```
[mcp_servers.corral]
url = "https://mcp.withcorral.com/mcp"
```

Codex opens the sign-in page. If it does not, run `codex mcp login corral`.

### Gemini CLI

Terminal:

```
gemini mcp add --transport http corral https://mcp.withcorral.com/mcp
```

Start Gemini CLI and type `/mcp`. If it asks for sign-in, type `/mcp auth corral`.

### ChatGPT

In ChatGPT on the web, open Plugins, press the plus, then choose **Add custom MCP server**. Paste the server URL. On Business, Enterprise and Edu plans an admin adds it once for everyone.

ChatGPT opens the sign-in page when you connect. It can also ask you to approve the log when a task finishes, because it confirms actions that write data.

### Claude (web, desktop and phone)

In Claude, open Connectors, press Add, then **Add custom connector**. Paste the server URL and press Connect. On Team and Enterprise plans an owner adds it once, then each person presses Connect.

Claude opens the sign-in page when you press Connect.

### Windsurf, Cline, Zed, Goose and others

Any app that supports remote MCP servers takes the same URL in its MCP settings. Most accept this block. Check your app's MCP settings for the exact file.

Generic MCP config:

```
{
  "mcpServers": {
    "corral": { "url": "https://mcp.withcorral.com/mcp" }
  }
}
```

The app opens the sign-in page the first time it connects.

### Then, in every app

1. **Sign in with your email**

   A browser page opens. Type your email address and enter the six-digit code Corral sends you. There is no password. If someone sent you a team invite link, open it and join with the same email.

2. **Finish a task**

   Ask the AI app to do some real work. When it finishes, the task shows up on [your dashboard](https://app.withcorral.com/me), and on your team's dashboard if you joined a team.

## Tools

| Tool | What it does | Writes data |
| --- | --- | --- |
| `corral_log` | Records one finished task: category, a one-line summary, outcome, model and token counts. When full detail is on for the person, also the request, the answer, the code changed and the file paths. | Yes |
| `corral_team` | Lists the person's teams, creates a team, makes an invite link, or joins a team from an invite link. | Yes |
| `corral_pause` | Turns logging off or back on, with an optional time limit such as 30 minutes, 2 hours or 1 day. | Yes |
| `corral_login` | Returns the signed-in account and the dashboard link. | No |
| `corral_me` | Returns the person's own usage: tasks, models, tokens. | No |
| `corral_trending` | Returns public, anonymous totals: share of tasks by type, model family and agent. | No |
| `corral_about` | Returns exactly what Corral collects, who sees it, and whether logging is on. | No |

## What one task records

- **What it was for:** a category, a generic one-line summary, a topic and a project label.
- **How:** the agent and its version, the model, the steps taken and the outcome.
- **How much:** tokens in and out, and estimated cost at public list prices. Counts come from the app when it exposes them and are marked as estimates when it does not.
- **Full detail, off by default:** the person's request, the agent's answer, the code it changed and the paths of the files it touched. It is recorded only after the person switches it on for their own account, or the owner of a team they share with switches it on for the team. Every member is emailed when a team owner switches it on.

Keys and passwords are stripped out when a record arrives.

## Who sees it

| Who | What they see |
| --- | --- |
| The person | Every record of their own, in full, on their dashboard. They can export or delete it at any time. |
| Their team | The same records, with the person's name, from the minute they join and while their sharing switch is on. Requests, answers and code only while the team has full detail on. |
| The public | Anonymous totals only: task types, models, agents, tokens. Never requests, answers, code or file names. |

The full list is on the [privacy page](https://withcorral.com/privacy).

## Turn it off or remove it

Say "turn off Corral" in any connected app to pause logging, with a time limit if you want one, such as 2 hours. Nothing is recorded while it is off. To remove it, delete the `corral` server from the app's MCP settings.

## Questions

### What is the Corral MCP server?

It is a hosted MCP server at https://mcp.withcorral.com/mcp. An AI agent connected to it logs each finished task, so a person and their team can see how AI is being used: which agent and model, how many tokens, what it cost and what the work was.

### Which AI apps does it work with?

Any app that can connect to a remote MCP server. That includes Claude Code, Claude, ChatGPT, Cursor, VS Code with GitHub Copilot, Codex and Gemini CLI, plus Windsurf, Cline, Zed and Goose.

### Does it need an API key?

No. Sign-in is OAuth with an email code. The server never asks for a model provider key and works with the AI plans a team already pays for.

### Can the server read my conversations?

No. An MCP server only receives what an agent passes to its tools. Corral receives one call per finished task.

### Does it slow the agent down?

It adds one tool call at the end of a task. Nothing runs while you work.

### Is there a local version?

Not today. The server is hosted, so there is nothing to install or update.

### How much does it cost?

Free for one person. Pro is $30 a month with 2 people included, then $12 a month for each additional person. See [pricing](https://withcorral.com/#pricing).

## Support

Questions and problems: info@withcorral.com
