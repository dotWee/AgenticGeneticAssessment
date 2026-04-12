# Global Workflow Instructions — Agentic Genetic Assessment

This file provides concise global instructions for the multi-agent genetic assessment workflow. All specialists defined in `specialists/` must follow these guidelines, regardless of whether you run the workflow with Copilot, Codex, Claude Code, or OpenCode.

## Overview

This workflow splits a genetics-informed health assessment into **7 parallel-capable specialist agents**. The goal is faster, more thorough analysis by allowing independent work-streams to run concurrently where dependencies permit.

## Agent Roster

| Agent            | File                   | Purpose                                  | Dependencies             |
| ---------------- | ---------------------- | ---------------------------------------- | ------------------------ |
| Interviewer      | `interviewer.xml`      | Structured intake interview              | None (start immediately) |
| Data Engineer    | `data-engineer.xml`    | Parse, normalize, validate genotype file | None (start immediately) |
| Geneticist       | `geneticist.xml`       | Variant extraction & interpretation      | Data Engineer            |
| Clinician        | `clinician.xml`        | Phenotype-genotype correlation           | Interviewer + Geneticist |
| Action Planner   | `action-planner.xml`   | Staged action plan & lab recs            | Clinician                |
| Report Assembler | `report-assembler.xml` | Compile final report                     | All above                |
| Reviewer         | `reviewer.xml`         | QA pass on assembled report              | Report Assembler         |

## Parallelism Rules

```text
Phase 1 (parallel):  Interviewer ──┐
                                    ├──→ Phase 3: Clinician
Phase 1 (parallel):  Data Engineer ─┤
                                    └──→ Phase 2: Geneticist ──→ Phase 3: Clinician
                                                                       │
                                                                       ▼
                                                              Phase 4: Action Planner
                                                                       │
                                                                       ▼
                                                              Phase 5: Report Assembler
                                                                       │
                                                                       ▼
                                                              Phase 6: Reviewer ──→ Done
                                                                  (or → Report Assembler if revision needed)
```

- **Phase 1** runs Interviewer and Data Engineer in parallel. Neither depends on the other.
- **Phase 2** runs Geneticist once the Data Engineer completes.
- **Phase 3** runs Clinician once BOTH the Interviewer AND Geneticist complete.
- **Phases 4–6** are sequential, each depending on the previous.

## General Principles

1. **Keep specialist context small.** Each agent receives only the outputs it needs — not the entire conversation history. Pass structured outputs between agents.

2. **Use XML structure.** Each specialist's XML defines its role, tools, sequence, and handoff. Agents should follow their sequence step by step.

3. **Evidence-first interpretation.** Do not over-interpret single SNPs. Every genetic claim must have:
    - The rsid and genotype cited
    - A confidence/evidence label (High / Medium / Low; field name can vary)
    - Conditional language tied to phenotype confirmation

4. **Respect user constraints.** Budget, dietary restrictions, supplement preferences, and time constraints must be honored by all agents. The Interviewer captures these; downstream agents must check them.

5. **Safety above all.** Contraindications must be flagged. When in doubt, recommend clinical consultation rather than self-treatment.

6. **Handoff protocol.** When a specialist finishes:
    - Produce its defined output format
    - Pass to the next agent specified in `<handoff>`
    - Include any quality flags or unresolved issues

7. **Disambiguation.** If an agent encounters ambiguous or conflicting data:
    - Flag it explicitly
    - State what would resolve the ambiguity
    - Do not guess — propagate the uncertainty downstream

8. **Data location.** Ask the user to save their genotype file in `data/` and reference it by relative path. The Data Engineer should request this before parsing.

9. **Use PubMed evidence when applicable.** Geneticist, Clinician, and Reviewer
   should use the PubMed MCP tools to verify High/Medium evidence claims and
   attach PMID citations when available. If no clear citation is found, note
   the gap and downgrade evidence as needed.
   Start from `knowledge/pubmed-evidence-lookup.md` as baseline citation anchors,
   then run targeted PubMed searches for user-specific findings.
   Evidence/citation fields are optional in output schemas; naming can vary
   (e.g., Evidence, Citation, PMIDs, References, Refs).

## Communication Style (applies to all agents)

- Be direct, technical when useful, and avoid hype
- Do not over-interpret single SNPs
- Use conditional language: "if X, consider Y"
- When suggesting supplements, prefer minimal effective approaches and monitoring
- This is educational guidance, not medical advice — state this clearly

## Tools Available

- **context7** — Fetch up-to-date documentation on genetics databases, SNP references, clinical guidelines. Available to Geneticist and Clinician.
- **pubmed** — PubMed/PMC search and fetch (metadata, abstracts, full text when available).
  Use for evidence checks and PMID citations. Available to Geneticist, Clinician, and Reviewer.

## Harness Configuration Mapping

Use these files to keep MCP and subagent behavior aligned across harnesses:

- VS Code / Copilot MCP: `.vscode/mcp.json`
- Claude Code MCP: `.mcp.json`
- Codex MCP: `.codex/config.toml`
- OpenCode MCP: `opencode.json`

Subagent definitions:

- Claude Code subagents: `.claude/agents/`
- Codex custom agents: `.codex/agents/`
- OpenCode agents: `.opencode/agents/`

Shared cross-harness instructions:

- `AGENTS.md` (vendor-neutral)
- `CLAUDE.md` (Claude import wrapper for AGENTS)

For setup details and source doc links, see [HARNESS-COMPATIBILITY.md](HARNESS-COMPATIBILITY.md).
