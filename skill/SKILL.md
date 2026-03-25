---
name: troubleshooting-guide
description: >
  Use this skill to convert any product help article, setup guide, or feature doc into a
  structured Operations Debugging Checklist (.docx) for ops and support teams to diagnose
  client-reported issues.

  Trigger when the user:
  - Uploads or references a product help doc, setup guide, or feature article (PDF, DOCX, etc.) and ask to build a troubleshooting guide
  - Asks to build a checklist, debugging guide, ops runbook, or support escalation document
  - Mentions "operations team", "client issue", "what to check when X does not work", or "troubleshooting guide"
  - Wants to interrogate a document feature-by-feature to extract prerequisites and dependencies

  Workflow: (1) Read and deeply analyse the document, (2) Interrogate the user feature-by-feature
  via ask_user_input — questions generated dynamically from what the document says, never from
  fixed templates, (3) Output a .docx with per-feature debugging steps, prerequisite checks,
  and an escalation matrix.

  Works even if the user only provides a file path — PDF and DOCX reading handled automatically.
---

# Ops Checklist Builder

## What This Skill Does

Transforms any product help document into a **professional Operations Debugging Checklist** —
a Word document structured so that any ops or support team member can:

1. Identify what a client is reporting (symptom)
2. Walk through a pre-defined checklist of configuration, setup, and dependency checks
3. Determine the root cause or confirm everything is correctly set up
4. Know when to escalate to the product team

---

## Phase 0: Read the Document

Before doing anything else, read the source document fully.

### If the document is a PDF (most common):
```bash
pdfinfo <path>
pdftotext <path> /tmp/product_doc.txt
cat /tmp/product_doc.txt
```

### If the document is a DOCX:
```bash
pandoc --track-changes=all <path> -o /tmp/product_doc.md
cat /tmp/product_doc.md
```

Read every word. After reading, proceed to Phase 1 immediately — do NOT ask for confirmation.

---

## Phase 1: Structural Analysis

Read the full document as a **seasoned product operations expert** who has seen hundreds of
client support tickets. Your goal is to understand the product deeply enough that you could
personally diagnose any issue a client raises.

As you read, build an internal inventory:

**For every feature or module described:**
- What is it called? What does it do for the end user?
- What does an ops team member actually need to *do or check* to set it up?
- What specific steps, screens, toggles, codes, or configurations are mentioned?
- What does the document say must happen BEFORE this feature works?
- What would cause this feature to silently fail or appear broken to a client?

**For every action or setup step described:**
- Who performs it — the ops team, the client, an admin, an external system?
- Is it a one-time setup or something that needs to be repeated?
- What exactly is being configured — a field, a toggle, a code, a quota, an integration?
- What is the specific name of the screen, panel, or location where this happens?

Present a concise structural summary to the user before starting questions:
One line per feature — name, what it does, and what the document says is needed for it to work.
This is for the user to validate your reading, not to seek approval. Keep it brief and factual.

---

## Phase 2: Dynamic Interrogation

This is the core of the skill. Process features one by one. For each feature, you will:
1. Read what the document specifically says about it
2. Reason about what could go wrong based on that
3. Generate 6–10 targeted questions from that reasoning
4. Ask them via `ask_user_input` always
5. Confirm the checklist before moving to the next feature

### The Fundamental Rule: Questions Come From the Document, Not From a Template

**Do not apply a fixed set of question categories to every feature.**
Every feature in every product is different. A widget embed feature has different failure
modes than a quota configuration step. A voice campaign feature has different prerequisites
than a conversation history toggle.

Your job in Phase 2 is to read what the document says about a specific feature and ask:

> *"Given exactly what this document describes about this feature — the steps, the screens,
> the configurations, the dependencies — what are the specific things that could go wrong
> or be missed that an ops team should check?"*

Generate your questions entirely from the answer to that question.
Read the interrogation reasoning guide: `references/interrogation-reasoning.md`

---

### How to Generate Questions for a Feature

Before writing any question for feature F, answer these five prompts internally:

**1. What does the document explicitly describe for this feature?**
List the specific steps, toggles, screens, codes, configurations, or integrations mentioned.
These are your raw material. Each one is a potential checklist item.

**2. What is the exact failure scenario for each described step?**
For every described step: what happens if this step is skipped, misconfigured, or incomplete?
What would the client see or not see? Each failure scenario maps to a question.

**3. What does the document imply but not explicitly state?**
If the document says "insert the widget code into your website", it implies:
- the code must be in the correct location on the page
- the live site (not staging) is being tested
- the code has not been modified or truncated
These implied dependencies are often where real issues hide.

**4. What is the most likely reason a client would raise a ticket for this feature?**
Think about the most common ops issues. Frame your questions around catching those first.

**5. What would a senior ops person check first if a client said "[feature] isn't working"?**
These are your highest-priority checklist items and should come first in your questions.

Once you have answered these five prompts, write 6–10 questions.
Each question must directly reference something the document describes — a specific step,
screen name, configuration field, or action. No generic questions.

---

### Question Quality Rules

**Good questions are specific to what the document describes.**
If the document mentions "METS configuration" and "CPM setup", ask about METS and CPM —
not about "billing" generically.

**Good questions map to a real, actionable check.**
Every question must correspond to something an ops team member can physically verify —
open a screen, look at a field, check a toggle, inspect a code snippet.

**Good questions use the product's own terminology.**
Use the exact names the document uses for screens, panels, and actions.
This makes the resulting checklist immediately usable by the ops team without translation.

**Good questions surface the most likely failure modes first.**
Don't bury the most probable root cause at question 8. Order by likelihood.

**Bad questions are generic and could apply to any product:**
  ❌ "Has billing been configured?"
  ❌ "Is the feature enabled?"
  ❌ "Are permissions set correctly?"

**Good questions name the specific thing this document describes:**
  ✅ "Has the CPM for Mio Guide conversations been configured in METS?"
  ✅ "Is the Mio Guide button toggled ON inside the Mio Panel in the CRM?"
  ✅ "Has the widget embed code been inserted before the closing </body> tag on the live page?"

---

### Interrogation Flow Per Feature

```
Step 1 — Announce
  Name the feature. One sentence on what it does, per the document.

Step 2 — Reason (internal)
  Apply the five prompts to this specific feature.
  Generate 6–10 questions from what the document says.

Step 3 — Ask via ask_user_input
  Use 2–4 ask_user_input calls per feature (max 3 questions per call).
  Match question type:
    - Single-select: binary checks (yes/no, done/not done, active/inactive)
    - Multi-select: "which of these could be the issue?" or "which apply?"
    - Rank: ordering by likelihood or priority

Step 4 — Follow-up if needed
  If an answer reveals a gap (e.g. "No, this step was not done"),
  ask one targeted follow-up before moving on.

Step 5 — Confirm
  Summarise checklist items captured for this feature in 3–5 bullets.
  Ask: "Does this cover [Feature]? Anything to add or change?"

Step 6 — Move on
  Next feature.
```

Do not stop until every feature and action in the document has been interrogated.

---

### Final Round: Escalation Questions

After all features are done, run one final ask_user_input round across the whole product:
- What issues cannot be resolved by ops and must go to product/engineering?
- Is there a standard escalation channel or ticket process?
- What information should ops collect before escalating?
These answers feed the Escalation Matrix in the document.

---

## Phase 3: Generate the Word Document

After all features are interrogated and confirmed, generate the `.docx`.
Read `/mnt/skills/public/docx/SKILL.md` before writing any code.

### Document Structure

```
Cover Page
  Title: "[Product Name] — Operations Debugging Checklist"
  Subtitle: "Internal Reference Document for Operations & Support Teams"
  Version | Date | Prepared for: [Ops Team]

Table of Contents

Section 1: Introduction
  1.1 Purpose of This Document
  1.2 How to Use This Checklist
      (read symptom → go to feature section → run checks in order → escalate if needed)
  1.3 Glossary of Key Terms
      (all product-specific terms from the document, defined in plain English)

Section 2: Product & Feature Overview
  Brief product description (2–3 sentences from the document)
  Feature Summary Table — columns: Feature Name | What It Does | Key Prerequisites

Section 3: Debugging Checklists
  One sub-section per feature, titled exactly as the document names it.

  For each feature:

    [Feature Name]
    ────────────────────────────────────────
    What It Does
      1–2 sentences. Plain English. What the client sees when it works correctly.

    Common Symptoms (What the Client Might Report)
      Bullet list of realistic client complaints, derived from interrogation.

    Pre-Requisites
      Numbered list. All must be true before debugging begins.
      Format: [What must be true] — [Where to verify it]

    Debugging Checklist
      Numbered. Each item:

        ☐ [N]. [What to check — specific, one action only]
             Where to check: [Exact screen / panel / location]
             Expected state: [What "correct" looks like]
             If not correct: [Immediate next action]

      Tag each: [CRITICAL] = feature won't work without this | [OPTIONAL] = edge case / enhancement
      Order: most likely root cause first.

    Escalation Triggers for This Feature
      Bullet list: "Escalate to product team if..."

Section 4: Escalation Matrix
  Table — columns: Symptom | First Check | Escalate If | Escalate To | Info to Collect First
```

### Formatting Rules

- Font: Arial, 12pt body
- Page: US Letter (12240 × 15840 DXA), 1-inch margins
- Never unicode bullets — use `LevelFormat.BULLET` with numbering config
- Checklist ☐: `new TextRun({ text: "\u2610 " })` then item text
- Tables: `ShadingType.CLEAR`, header fill `D5E8F0`, always `WidthType.DXA`
- Footer: page number centred
- Header: document title left, section name right

Save to `/mnt/user-data/outputs/ops-checklist-[product-name].docx`
Call `present_files` to deliver.

---

## Writing Style for the Document

Audience: ops and support team, not developers.

- Imperative voice: "Verify that...", "Check whether...", "Confirm that..."
- One action per checklist item — never bundle two checks into one line
- Use the product's exact screen/panel/feature names throughout
- [CRITICAL] = must pass for feature to work | [OPTIONAL] = edge case, not blocking