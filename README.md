# Operations Checklist Guide

A Claude Code skill that converts any product help article, setup guide, or feature doc into a structured **Operations Debugging Checklist** (`.docx`) for ops and support teams.

## What It Does

Given a product help document (PDF or DOCX), this skill:

1. **Reads and analyses** the document as a seasoned product operations expert
2. **Interrogates feature-by-feature** via dynamic questions generated from what the document says (never from fixed templates)
3. **Outputs a `.docx`** with per-feature debugging steps, prerequisite checks, and an escalation matrix

## Skill Structure

```
skill/
├── SKILL.md                          — Main skill definition and workflow phases
└── reference/
    └── Interrogation Reasoning Guide.md   — Reasoning framework for generating checklist questions
```

## Installation

Copy the `skill/` folder into your Claude Code skills directory:

```bash
cp -r skill/ ~/.claude/skills/troubleshooting-guide/
```

## Triggering the Skill

Use `/troubleshooting-guide` in Claude Code, or describe your need:

- "Build a troubleshooting guide from this PDF"
- "Create an ops debugging checklist from this setup doc"
- "Turn this help article into a support runbook"
- "What should ops check when X doesn't work?"

## Output

A `.docx` Operations Debugging Checklist containing:

- **Feature Overview Table** — name, what it does, key prerequisites
- **Per-Feature Debugging Checklists** — ordered by most likely root cause, tagged `[CRITICAL]` / `[OPTIONAL]`
- **Common Symptoms** — realistic client complaints per feature
- **Pre-Requisites** — what must be true before debugging begins
- **Escalation Matrix** — when to escalate, to whom, and what to collect first

## Interrogation Framework

The skill uses a 17-lens reasoning framework (`Interrogation Reasoning Guide.md`) to generate questions. Lenses include:

- Setup Sequence, Configuration Completeness, Activation State
- Code/Embed, Quota/Allocation, Access/Visibility
- Data Prerequisites, Integration/Connection, Environment/Deployment
- Notification Delivery, State Machine, Caching/Propagation
- Multi-Tenancy, Data Format, Concurrency, Audit Trail, Fallback/Graceful Degradation

Questions are always derived from the source document — never generic templates.
