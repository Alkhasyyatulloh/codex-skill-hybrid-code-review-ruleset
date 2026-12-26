# Hybrid Code Review Ruleset Skill for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

A hybrid code review ruleset skill for ChatGPT/Codex that combines deterministic checks with LLM review.

Use it when: LLM-only review misses obvious issues and linters miss design problems.

It produces: A ruleset: deterministic checks first, LLM review prompts second, severity levels, and false-positive handling.

## Agent instructions

When a request matches this skill, follow the Hybrid Code Review Ruleset Skill for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- Languages and frameworks
- Existing linters/CI
- Past bugs that reached production

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Deterministic layer first

Linters, type checks, secret scanning, dependency audit run before any LLM.

### 2. LLM layer for judgment

Logic, naming, missing tests, and design fit, with file/line references.

### 3. Severity that means something

Blocker, should-fix, nit; only blockers stop merge.

### 4. Rules from real bugs

Each escaped bug becomes a check or a review prompt.

### 5. False-positive budget

Track noisy rules; tune or delete rules reviewers always ignore.

## Output format

A ruleset: deterministic checks first, LLM review prompts second, severity levels, and false-positive handling.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A ruleset: deterministic checks first, LLM review prompts second, severity levels, and false-positive handling.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Review is advisory; a human owns merge decisions on risky changes.
- Never paste secrets or private code into external tools without approval.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Intermediate (Sedang) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
