<div align="center">

# bugAgent

**AI-powered bug reporting that writes itself.**

Capture, analyze, and triage bugs automatically. Every report is enriched by Claude AI — root cause, severity, fix suggestions — and synced to Jira in seconds.

[![Website](https://img.shields.io/badge/bugagent.com-000000?style=for-the-badge&logoColor=39FF14)](https://bugagent.com)
[![Dashboard](https://img.shields.io/badge/Dashboard-app.bugagent.com-000000?style=for-the-badge)](https://app.bugagent.com)
[![MCP Server](https://img.shields.io/badge/MCP_Server-mcp.bugagent.com-000000?style=for-the-badge)](https://mcp.bugagent.com)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/invite/aZCUknpbU)
[![X](https://img.shields.io/badge/@thebugagent-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/thebugagent)

</div>

---

## What is bugAgent?

bugAgent is a multi-tenant AI software-testing platform for QA teams. Capture a bug from the Chrome extension, the dashboard, or any AI agent via MCP — Claude analyzes it, assigns severity, identifies root cause, and suggests a fix. Reports sync to Jira, feed your test case library, and trigger Playwright automations automatically.

```
Bug captured  →  Claude AI analysis  →  Jira sync  →  Playwright automation  →  Fix verified
```

---

## ✨ Features

| | |
|---|---|
| 🤖 **AI Bug Analysis** | Claude enriches every report with root cause, severity, and fix suggestions |
| 🔧 **MCP Native** | Every action is a Model Context Protocol tool — connect to Claude Desktop, Cursor, or any AI agent |
| 🎭 **Playwright Automation** | Write and run browser test scripts directly from the platform (JS & Python) |
| 📱 **Mobile Testing** | Appium-based mobile automation built in |
| 🔗 **Jira Sync** | Two-way OAuth sync — bugs and test cases stay in alignment |
| 🔍 **Exploratory AI** | Autonomous AI-driven exploratory test sessions |
| 🔒 **Security Scanning** | Automated security scans with actionable findings |
| 📊 **Analytics** | Quality score trends, test run history, and team performance |
| 💬 **Team Chat** | Real-time team chat with threads, mentions, and file sharing |

---

## 🚀 Quick Start

### Option 1 — Chrome Extension

Install the bugAgent Chrome extension, capture a bug on any page, and get an AI-enriched report in your dashboard instantly.

👉 **[Get the Chrome Extension](https://bugagent.com)**

### Option 2 — MCP Server

Add bugAgent to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bugagent": {
      "command": "npx",
      "args": ["-y", "bugagent-mcp"],
      "env": {
        "BUGAGENT_API_KEY": "ba_live_your_key_here"
      }
    }
  }
}
```

Then talk to Claude naturally:

```
Create a bug report: checkout throws a 500 when the cart has more than 10 items
```

```
Show me all open critical bugs for my project
```

```
Run the smoke test suite and show me any failures
```

👉 **[Full MCP setup guide →](https://github.com/bugagent/bugagent-mcp-quickstart)**

### Option 3 — REST API

```bash
curl -X POST https://mcp.bugagent.com/api/bugs \
  -H "Authorization: Bearer ba_live_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"title": "Checkout 500 on large carts", "severity": "s2", "description": "..."}'
```

👉 **[Full API reference →](https://bugagent.com/api-reference)**

---

## 📦 Repositories

| Repo | Description |
|------|-------------|
| [bugagent-mcp-quickstart](https://github.com/bugagent/bugagent-mcp-quickstart) | Connect bugAgent to Claude Desktop, Cursor, or any MCP client in minutes |
| [bugagent-examples](https://github.com/bugagent/bugagent-examples) | REST API, webhook, GitHub Actions, and automation code examples |

---

## 🔗 Links

- 🌐 **[bugagent.com](https://bugagent.com)** — product site, pricing, and docs
- 🚀 **[app.bugagent.com](https://app.bugagent.com)** — dashboard
- ⚙️ **[mcp.bugagent.com](https://mcp.bugagent.com)** — MCP server endpoint
- 📖 **[API Reference](https://bugagent.com/api-reference)**
- 🛠️ **[MCP Tools](https://bugagent.com/mcp)**
- 💬 **[Discord Community](https://discord.com/invite/aZCUknpbU)**
- 🐦 **[X / Twitter @thebugagent](https://x.com/thebugagent)**

---

<div align="center">
<sub>Built by <a href="https://testlauncher.com">TestLauncher</a> · Powered by <a href="https://anthropic.com">Anthropic Claude</a></sub>
</div>
