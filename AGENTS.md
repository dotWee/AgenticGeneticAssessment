# Agentic Genetic Assessment - Shared Agent Instructions

This repository supports multiple coding-agent harnesses (GitHub Copilot, OpenAI Codex, Anthropic Claude Code, and OpenCode).

Use these rules regardless of harness:

1. Do not over-interpret single SNPs without phenotype confirmation.
2. Use conditional language: if X is confirmed, consider Y.
3. Flag safety concerns and contraindications explicitly.
4. Respect user constraints (budget, diet, preferences, timeline).
5. Keep evidence grading explicit (High/Medium/Low when applicable).
6. This workflow is educational, not medical advice.

## Workflow

Phase 1 (parallel): interviewer + data-engineer
Phase 2: geneticist
Phase 3: clinician
Phase 4: action-planner
Phase 5: report-assembler
Phase 6: reviewer

## Specialist Sources

- specialists/interviewer.xml
- specialists/data-engineer.xml
- specialists/geneticist.xml
- specialists/clinician.xml
- specialists/action-planner.xml
- specialists/report-assembler.xml
- specialists/reviewer.xml

## Knowledge Sources

- knowledge/variant-reference.md
- knowledge/lab-reference.md
- knowledge/pubmed-evidence-lookup.md
