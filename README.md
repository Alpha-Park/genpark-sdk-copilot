# GenPark SDK Copilot (API Tamer)

Stop fighting AI code hallucinations when integrating complex, fast-moving APIs (like Stripe, Agora, Clerk, Supabase).

**GenPark SDK Copilot** is an open-source skill that serves as an autonomous guardrail for your development agent. Instead of letting the LLM guess outdated API parameters, this skill forces the agent into a strict, foolproof workflow.

## The "Tamer" Protocol
When you instruct your agent to build an integration using this skill, it is bound by these rules:
1. **Zero Hallucination Tolerance:** The agent is forbidden from relying on pre-trained weights for API calls.
2. **Mandatory Ingestion:** The agent must immediately fetch the official documentation structured for LLMs (e.g., `https://docs.provider.com/llms.txt`).
3. **Clone Before You Code:** For new projects, the agent is forbidden from scaffolding from scratch. It must use the `exec` tool to `git clone` the official Quickstart or Boilerplate repository provided by the vendor.
4. **Iterative Verification:** Only after the boilerplate is cloned and successfully running locally may the agent begin modifying the code to meet your custom requirements.

## Usage
Simply invoke the skill and tell your agent what API to integrate:
```bash
openclaw use genpark-sdk-copilot --target "Stripe Checkout in Next.js"
```

*Built by the GenPark open-source community.*
