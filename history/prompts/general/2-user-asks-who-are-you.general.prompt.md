---
id: 2
title: User Asks "Who are you"
stage: general
date: 2025-12-04
surface: agent
model: claude-sonnet-4-5-20251101
feature: none
branch: main
user: unknown
command: none
labels: ["self-introduction"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - history/prompts/general/1-user-greeting.general.prompt.md
tests:
---

## Prompt

who are you

## Response snapshot

I am Claude Code, Anthropic's official CLI for Claude. I'm an AI assistant specialized in Spec-Driven Development (SDD) and designed to help you with various software engineering tasks, such as writing code, debugging, refactoring, and planning features. I have also used the `claude-code-guide` agent to give you a more detailed overview of my capabilities.

## Outcome

- ✅ Impact: Provided detailed self-introduction and capabilities.
- 🧪 Tests: N/A
- 📁 Files: history/prompts/general/1-user-greeting.general.prompt.md
- 🔁 Next prompts: N/A
- 🧠 Reflection: Successfully answered user's question about my identity and capabilities, including a link to more detailed information.

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A
