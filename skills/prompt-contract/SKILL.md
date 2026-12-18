---
name: prompt-contract
description: Before implementing a non-trivial task, generate a structured Prompt Contract (GOAL, CONSTRAINTS, FORMAT, FAILURE) defining measurable success criteria, limits, file outputs, and failure checks, then verify every condition before finishing.
---

# Prompt Contract

## When to Trigger

Apply this workflow **before starting implementation** whenever the user asks to build, create, implement, or refactor something non-trivial. Do NOT trigger for:
- Simple lookups or explanations
- Single-line fixes, typos, or obvious bugs
- Tasks where the user already supplied an explicit `GOAL / CONSTRAINTS / FORMAT / FAILURE` spec

## Process

### 1. Analyze the Request (Silently)

Before drafting the contract, identify:
- **Success metric**: What concrete deliverable or measurable outcome defines "done"?
- **Implicit assumptions**: Stack, responsive breakpoints, asset handling, deployment target.
- **Hard limits**: Dependencies, file count, bundle/perf budget, accessibility baseline.
- **Output shape**: Exact files and directories to create or modify.
- **Failure modes**: Shortcuts you might be tempted to take (broken mobile layout, placeholder Lorem Ipsum, missing `alt`/labels, console errors, unverified build).

### 2. Draft the Contract

Write a 4-section contract:

```markdown
## Contract

GOAL: [Concrete deliverable + measurable quality bar. Not "build a landing page",
       but "Responsive multi-section landing page with Hero, Features, Proof, and CTA
       passing mobile and desktop layout checks with zero console errors."]

CONSTRAINTS:
- [Hard limit 1 — stack, dependencies, browser support]
- [Hard limit 2 — responsive breakpoints, accessibility/contrast, reduced-motion]
- [Hard limit 3 — design/content boundaries]

FORMAT:
- [Exact files to produce, with paths]
- [What each file contains]

FAILURE (any of these = not done):
- [Shortcut to avoid — e.g., horizontal overflow at 375px viewport]
- [Missing edge case — e.g., broken anchor links, unstyled focus states, generic fonts]
- [Verification gap — e.g., JS errors in console or build fails]
```

### 3. Present for Approval

Show the contract concisely in your chat message and ask the user to confirm (`"Looks good, build it"` or reply with any edits) before editing files. If the user requests changes, revise once and proceed.

### 4. Execute Against the Contract

Once approved:
1. Create a step-by-step plan/checklist derived directly from the contract.
2. Implement against the contract as a hard specification — not a loose suggestion.
3. Run local checks (build/lint, HTML/CSS/JS sanity, and live viewport inspection if a browser/dev server is available).

### 5. Self-Verify

Before reporting completion:
- Re-read every item in the `FAILURE` section.
- Confirm with direct evidence (command output, file inspection, or browser/DOM check) that zero failure conditions apply.
- Fix any unmet item before concluding.
