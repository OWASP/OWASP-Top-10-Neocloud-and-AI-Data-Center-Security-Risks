# Project Charter: OWASP Top 10 Neocloud and AI Data Center Security Risks

**Project leads:** Michael Katchinskiy, Yakir Kadkoda  
**License:** CC BY-NC-SA 4.0

## 1. Purpose and Goals

This project maintains a practical, vendor-neutral list of the most significant security risks to the infrastructure AI runs on, with guidance on how to reduce them.

We have two goals:

- Publish a community-reviewed release about once a year.
- Build a community that keeps the list current without depending on any one person.

Anyone who shares these goals is welcome to join us in [#project-neocloud-ai-infrastructure](https://owasp.slack.com/archives/C0C7MBFJLD6) on the OWASP Slack.

## 2. Target Audience

- **Neocloud providers and data center operators**, to review their attack surface and prioritize hardening.
- **Neocloud customers**, for procurement, security reviews and provider comparison.
- **Hybrid cloud security teams**, to secure AI hardware they run themselves.

## 3. Scope

**In scope:** the security of the infrastructure AI runs on, from the hardware and networks up to the platforms that operate it, the data and models stored on it, its supply chain, and the systems that run the facilities.

**Out of scope:** the security of AI models, applications and agents themselves, and physical security. We do not cover:

- **Prompts and outputs:** prompt injection, jailbreaks, guardrails and content filtering.
- **Agent behavior:** what an agent decides to do, how it uses its tools, and runtime monitoring of its actions.
- **Agent identity and permissions:** how agents sign in to business applications and what they may access there.
- **Agent connections:** MCP servers, plugins, and the gateways in front of them.
- **Model testing:** AI red teaming, safety evaluations and alignment.
- **AI use in the workplace:** unapproved AI tools, assistants inside business software, and data employees share with them.
- **AI coding tools:** coding assistants and the security of the code they write.
- **Physical security:** guards, fences, locks and cameras. The software systems that control physical access are in scope.

Other OWASP projects cover much of this, including the Top 10 lists for [LLM applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/), [agentic applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) and [MCP](https://owasp.org/projects/mcp-top-10). Where a risk overlaps with another OWASP list, we link to that list and cover only what is specific to AI infrastructure.

These topics matter here only when they put the infrastructure itself at risk. For example, how an agent is tricked is out of scope, but the access it has to a cluster's control plane is in scope, as it would be for a human administrator.

A risk that also exists in ordinary data centers belongs here only if AI infrastructure makes it materially more severe. The entry must explain why.
