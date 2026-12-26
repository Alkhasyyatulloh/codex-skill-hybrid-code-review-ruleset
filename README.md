# Hybrid Code Review Ruleset Skill for ChatGPT/Codex

A hybrid code review ruleset skill for ChatGPT/Codex that combines deterministic checks with LLM review.

This hybrid code review ruleset is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: LLM-only review misses obvious issues and linters miss design problems.

**Platform:** for ChatGPT/Codex  
**Tier:** Intermediate (Sedang)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A ruleset: deterministic checks first, LLM review prompts second, severity levels, and false-positive handling.

## Install

To install this hybrid code review ruleset: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (languages and frameworks; existing linters/ci; past bugs that reached production), then ask it to run the hybrid code review ruleset workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Small TypeScript team.

Output (shortened):

> Check list, LLM prompts, severity table.

See `examples.md` for three worked examples.

## Guardrails

- Review is advisory; a human owns merge decisions on risky changes.
- Never paste secrets or private code into external tools without approval.

## FAQ

**Is this hybrid code review ruleset official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [MCP Tool Safety Audit Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-mcp-tool-safety-audit)
- [Deep Research Subagent Brief Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-deep-research-subagent-brief)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
