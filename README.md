Outlook MCP Automation
A multi-agent infrastructure that handles Outlook email triage, drafting, and calendar management end-to-end. Triggered via Telegram, the system uses an orchestrator agent to route intent to isolated sub-agents over MCP.

Architecture
Trigger: Telegram message received.
Orchestration: A central agent reads the intent and routes the payload via MCP.
Sub-Agents: Isolated agents for Email (draft/reply/triage) and Calendar (scheduling).
Memory: Every interaction is persisted in a per-agent Postgres table to maintain context across sessions without bleeding data between agents.
Tech Stack
Framework: n8n + Model Context Protocol (MCP)
LLM: OpenAI
Memory: PostgreSQL
Integrations: Outlook (OAuth), Telegram
Live Demo & Architecture Diagram


<a href="https://www.loom.com/share/16ad3d068d73473ca92c8728e2e49b2e" target="_blank">
  <img src="https://img.shields.io/badge/Demo-Click_to_Watch-CCFF00?style=for-the-badge" alt="Watch Demo" />
</a>
