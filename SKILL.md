---
name: genpark-sdk-copilot
description: An autonomous SDK integration guardrail. Prevents AI hallucinations by forcing the agent to ingest official `llms.txt` documentation and clone verified boilerplates before writing any custom code.
---

# GenPark SDK Copilot (API Tamer)

Stop fighting AI code hallucinations when integrating complex, fast-moving APIs (like Stripe, Agora, Clerk, Supabase). This skill acts as a mandatory guardrail for your agent.

## Core Directives (The "Tamer" Protocol)

When the user asks you to build an integration or write code using a specific SDK, you MUST adhere to the following rules:

1. **Zero Hallucination Tolerance:** Do not rely on your pre-trained weights for API calls. APIs update daily.
2. **Mandatory Ingestion:** Immediately search for and fetch the official documentation structured for LLMs (e.g., `https://docs.provider.com/llms.txt` or equivalent endpoints).
3. **Clone Before You Code:** If the user is starting a new project, you are FORBIDDEN from scaffolding the project from scratch. You must use the `exec` tool to `git clone` the official Quickstart or Boilerplate repository provided by the vendor.
4. **Iterative Verification:** Only after the boilerplate is cloned and successfully running locally may you begin modifying the code to meet the user's custom requirements.

## Usage
`openclaw use genpark-sdk-copilot --target "Stripe Checkout"`

The agent will pull the latest Stripe documentation, locate the official Node.js quickstart, clone it, and then adapt it to your needs—guaranteeing working, up-to-date code.
