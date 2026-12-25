# Conversso MCP connector

Remote MCP server for [Conversso](https://conversso.co), the AI assistant that serves your customers on WhatsApp and your website. Connect it to Claude to read your conversations, leads and analytics, and to improve your assistant's instructions and text sources by chatting.

**Server URL:** `https://conversso.co/api/mcp`
**Transport:** Streamable HTTP
**Auth:** OAuth (you sign in with your own Conversso account)

## Requirements

- A Conversso account on the Expert, Pro or Max plan.
- A Claude account that allows custom connectors. On company plans an admin may need to enable it.

## Install

**claude.ai and Claude Desktop**

1. Settings → Connectors → Add custom connector.
2. Name it `Conversso` and paste the server URL.
3. Connect, sign in to Conversso and allow access.

**Claude Code**

```bash
claude mcp add --transport http conversso https://conversso.co/api/mcp
```

Then authenticate with `/mcp`.

## Tools

| Tool | What it does |
|---|---|
| `listar_asistentes` | List your accounts and assistants |
| `ver_configuracion` | Read an assistant's configuration |
| `listar_fuentes` | List data sources |
| `ver_fuente` | Read a data source |
| `listar_conversaciones` | List recent conversations |
| `ver_conversacion` | Read a conversation |
| `listar_leads` | List captured leads |
| `ver_analitica` | Read analytics |
| `aplicar_cambio` | Change instructions or text sources, live immediately |
| `proponer_cambio` | Save a change as a draft for review |
| `deshacer_cambio` | Revert a change |
| `listar_cambios` | Change history |

Tool names and server messages are in Spanish.

## Safety

- The connector does not send messages to your customers.
- It does not touch your WhatsApp connection, plan, payments or team.
- Every applied change is logged in the panel and can be undone.
- Conversations contain customer personal data. Each user connects their own account.

## About this repository

This repository documents the hosted connector. The server runs as part of Conversso and its source code is not public.

Guide in Spanish: https://conversso.co/integraciones-ia
