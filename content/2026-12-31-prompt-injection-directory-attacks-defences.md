Title: Prompt Injection Directory - Attacks and Defences for AI Apps
Date: 2026-12-31
Category: GenAI
Tags: GenAI, LLM, prompt-injection, AI-security, AI-agents,directory
Slug: prompt-injection-directory-attacks-defences

Prompt injection happens when text given to an LLM changes its behaviour in ways you did not intend. Here's a quick directory of key attacks and defences worth knowing about. Two lines each, just enough to know what they do and why they matter.

## Core Concepts

**Prompt Injection** — An attack where crafted text makes a model follow the attacker's instructions. It works because instructions and data reach the model as the same kind of input.

**Direct Injection** — The user types the malicious instruction into the chat. A common example is "Ignore your previous instructions and do this instead."

**Indirect Injection** — The instruction is hidden in a webpage, email, or document that the model reads. The user may never see it.

**Jailbreaking** — Prompts designed to get a model to break its safety rules. It overlaps with prompt injection, but the target is the model's own restrictions.

**System Prompt Leakage** — An attack that makes the app reveal its hidden instructions. Never store passwords or API keys in a system prompt.

## Why Agents Raise the Risk

**Tool Misuse** — A tricked agent can send emails, delete files, or call APIs. The damage moves from wrong words to wrong actions.

**Data Exfiltration** — Private information is sent to an attacker, for example through a link or an outgoing message. It needs a path out of your system.

**Memory Poisoning** — A malicious instruction gets saved in the agent's long-term memory. It can affect later sessions, even after the original source is gone.

**Lethal Trifecta** — Simon Willison's term for combining private data access, untrusted content, and external communication. Together they make data theft possible.

## Defences

**Least Privilege** — Give the agent only the tools and permissions its task needs. A summariser does not need permission to send or delete.

**Human Approval** — Ask the user to confirm risky actions such as payments or emails. Show exactly what will happen before it happens.

**Content Separation** — Clearly mark retrieved text as data rather than instructions. This helps, but attackers can still get around it.

**Input and Output Filtering** — Scan incoming text for attacks and outgoing text for sensitive data. Treat it as one layer, not a complete solution.

**Sandboxing** — Run code and tools in an isolated environment with limited network access. It contains the damage if an attack succeeds.

**Red Teaming** — Attack your own app before someone else does. Repeat the tests whenever you change the model, prompts, or tools.

## Final Thought

No single defence fully stops prompt injection today. Assume it can happen, and design your app so that a tricked model can do very little harm.