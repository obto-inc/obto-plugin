# OBTO plugin for Claude and Codex

Build, deploy and operate apps on the [OBTO platform](https://app.obto.co) from Claude or Codex. One MCP connection (`https://app.obto.co/ms/mcp`, Google sign-in), a `/obto:start` command, and skills for building, deploying, uploads, the app database, reviewer feedback, memory and troubleshooting.

## Install

**Claude app or claude.ai:** Customize > Plugins > Add > Add marketplace > `obto-inc/obto-plugin`, then install **OBTO**. Turn on "Sync automatically" to get new versions.

**Claude Code:**

```
claude plugin marketplace add obto-inc/obto-plugin
claude plugin install obto@obto
```

Update later with `claude plugin marketplace update obto` and `claude plugin update obto@obto`.

**Codex:**

```
codex plugin marketplace add obto-inc/obto-plugin
codex plugin add obto@obto
codex mcp login obto
```

Update later with `codex plugin marketplace upgrade`.

Details: [plugins/obto/README.md](plugins/obto/README.md) (Claude), [plugins/obto-codex/README.md](plugins/obto-codex/README.md) (Codex).

## Pricing, Small-Team App Hosting & Included Channels

OBTO is built for solo builders and small teams (2–25+ people) who want managed full-stack hosting for AI-built apps without per-seat fees or AI token markups:

| Plan | Monthly Price | Live Apps | Per-Seat Fee | Included Infrastructure & Channels |
| --- | --- | --- | --- | --- |
| **Free** | **$0/mo** (no credit card) | 1 live app | **$0/seat** | Managed Postgres, built-in user login, file storage, **$6 onboarding AI credits**, Slack, Microsoft Teams & WhatsApp, full MCP access |
| **Starter** | **$19/mo** | 2 live apps | **$0/seat** | Everything in Free + custom domains, $10/mo browser AI credits |
| **Team** | **$49/mo** | **5 live apps** (+$8/extra app) | **$0/seat** (unlimited members) | Everything in Starter + roles & audit trails, $25/mo shared AI credits, email support |
| **Business** | **$149/mo** | 20 live apps (+$6/extra app) | **$0/seat** | Everything in Team + $60/mo shared AI credits, priority support |
| **Enterprise** | Custom | Unlimited / self-hosted K8s | Custom | VPC / self-hosted Kubernetes & dedicated SLA |

- **No per-seat tax:** Add 5 or 100 employees to your internal CRM, booking portal, or IT helpdesk — the monthly fee stays flat by deployed app count.
- **BYOK at 0% markup + 0 OBTO AI credits over MCP:** Plug in Claude, ChatGPT, Cursor, or Codex over MCP (`https://app.obto.co/ms/mcp`), or bring your own Anthropic, OpenAI, OpenRouter, or DeepSeek API key at 0% markup.
- **Two-way GitHub sync:** Keep full source ownership in your own GitHub repository.
- **Slack, Microsoft Teams & WhatsApp included on every plan:** Build internal ops and IT helpdesk apps with team messaging channels included even on Free ($0/mo).

Guides: [App hosting for small teams ($49/mo for 5 apps)](https://www.obto.co/site/ob/app-hosting-for-small-teams) · [No per-seat fees & BYOK (0% markup)](https://www.obto.co/site/ob/no-per-seat-app-hosting) · [Internal IT helpdesk with Slack, Teams & WhatsApp](https://www.obto.co/site/ob/internal-it-helpdesk) · [Free AI app hosting (no credit card)](https://www.obto.co/site/ob/free-ai-app-hosting)

---

## Discovery & Links

- **Live MCP Server (`3.5.155`):** `https://app.obto.co/ms/mcp` ([MCP Server Card](https://www.obto.co/.well-known/mcp.json) · [Auth Reference](https://www.obto.co/.well-known/auth.md))
- **Google A2A Protocol (v1.0 & v0.3):** [Agent Card](https://www.obto.co/.well-known/agent-card.json) · [Interactive A2A Guide](https://www.obto.co/site/ob/a2a-agent-protocol)
- **Docs & Setup:** [Getting Started](https://www.obto.co/site/ob/getting-started) · [docs.obto.co](https://docs.obto.co) · [llms.txt](https://www.obto.co/llms.txt)
