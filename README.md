# AI Code Review Checklist Skill for ChatGPT/Codex

An AI code review checklist skill for ChatGPT/Codex that reviews diffs for bugs, security, and missing tests before merge.

This AI code review checklist is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: AI-written code ships fast and reviewers miss the same classes of bugs every time.

**Platform:** for ChatGPT/Codex  
**Tier:** Intermediate (Sedang)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A review: correctness risks, security issues, test gaps, and readability notes, ranked by severity with file/line refs.

## Install

To install this AI code review checklist: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (the diff or pr description; project conventions; risk areas (auth, payments, data)), then ask it to run the AI code review checklist workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> PR adds checkout discount.

Output (shortened):

> Logic + abuse-case review, test gaps.

See `examples.md` for three worked examples.

## Guardrails

- Defensive review only; no exploit code beyond a minimal proof of the bug.
- Never approve on vibes: cite the line and the failure mode.

## FAQ

**Is this AI code review checklist official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [MCP Server Design Planner Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-mcp-server-design-planner)
- [Research Visual Explainer Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-research-visual-explainer)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
