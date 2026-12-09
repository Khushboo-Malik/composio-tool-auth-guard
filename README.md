# MCP Tool-Call Auth & OAuth Scope Guard (Concept for Composio)

> Unofficial concept by Khushboo Malik for Composio.

I was exploring how Composio connects AI agents to production workplace tools and noticed how risky unguarded write calls or expired OAuth scopes can be. So I built a small scope and policy gate that checks every tool call before execution, pauses high-impact writes for approval, and blocks missing scopes. It runs on mock data to show the flow.

## Live Demo
https://khushboo-malik.github.io/composio-tool-auth-guard/

## What it demonstrates
- Pre-execution OAuth scope verification against masked connection tokens (`cmp_oauth_••••(sample_token_masked)`)
- Human-in-the-loop approval queue for write and money-moving tool calls
- Idempotency key enforcement on mutation calls and expired-token simulation