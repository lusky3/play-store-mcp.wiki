# Play Store MCP Server

An MCP (Model Context Protocol) server that connects to the Google Play Developer API. Deploy apps, manage releases, respond to reviews, and monitor app health — all through your AI assistant.

**Hosted server:** `https://play.run.mcp-use.com/mcp`

> **Note:** The hosted server runs on a free hosting plan, so availability is not guaranteed and occasional outages may occur. For production use, run your own instance with `uvx` or Docker (see [Getting Started](Getting-Started)).

## Quick Navigation

- [Getting Started](Getting-Started) — Installation, credentials, and first run
- [Configuration](Configuration) — MCP client setup and environment variables
- [Tools Reference](Tools-Reference) — Complete reference for all 117 MCP tools
- [Publishing & Deployment](Publishing-and-Deployment) — Deploy apps, promote releases, manage rollouts
- [Store Listings](Store-Listings) — Manage app titles, descriptions, and localization
- [Reviews](Reviews) — Fetch and reply to user reviews
- [Subscriptions & In-App Products](Subscriptions-and-In-App-Products) — Monetization management
- [Orders & Purchases](Orders-and-Purchases) — Order lookups, purchase acknowledgement, refunds, and external transactions
- [Testers](Testers) — Manage testing track access
- [Account & App Management](Account-and-App-Management) — Users, grants, data safety, app recovery, device tier configs
- [Uploads & Downloads](Uploads-and-Downloads) — Upload APKs/bundles/images and download build artifacts
- [Batch Operations](Batch-Operations) — Deploy to multiple tracks at once
- [Validation](Validation) — Validate inputs before API calls
- [Troubleshooting](Troubleshooting) — Common errors and solutions

## Requirements

- Python 3.11+
- Google Cloud service account with Play Developer API access
- An MCP-compatible client (Claude Desktop, Kiro, Gemini CLI, etc.)
