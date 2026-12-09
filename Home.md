Welcome to the kfuse Wiki

Never wake up to a $200 Claude Code bill.**

`kfuse` is a lightweight, local-first Go proxy that sits between your AI coding agents (Claude Code, OpenAI Codex CLI, Cline, Roo Code, Cursor) and upstream LLM providers. It enforces hard USD budget caps, breaks runaway tool-call retry loops, and redacts sensitive secrets before any payload leaves your machine.

## Documentation Index

* **[Getting Started](Getting-Started)** — Installation, quick setup, and running your first wrapped agent session.
* **[Configuration Guide](Configuration-Guide)** — Deep dive into `~/.kfuse/config.yaml`, project-level `.kfuse.yaml`, and environment variables.
* **[Core Guardrails](Core-Guardrails)** — How budget accounting, loop detection, secret redaction, and auto-downgrade work under the hood.
* **[Gateways & Custom Providers](Gateways-and-Custom-Providers)** — Routing traffic through LiteLLM, AWS Bedrock, Azure OpenAI, OpenRouter, or DeepSeek.
* **[CLI Reference & Receipts](CLI-Reference)** — All commands, flags, audit logs, and ASCII session receipts.
