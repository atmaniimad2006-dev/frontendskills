---
name: reverse-prompt
description: Before implementing any non-trivial build (such as a landing page, new feature, script, or refactor), ask the user 5+ targeted clarifying questions with recommended defaults to surface non-obvious preferences, assumptions, and constraints.
---

# Reverse Prompt

## When to Trigger

Apply this workflow **before starting implementation** whenever the user asks to build, create, implement, or refactor something non-trivial. Do NOT trigger for:
- Simple lookups, research, or information gathering
- Single-line fixes, typos, or obvious bugs
- Tasks where the user has already provided exhaustive, specific instructions

## Process

### 1. Analyze the Request

Before generating questions, silently identify:
- **Stated requirements**: What the user explicitly asked for
- **Implicit assumptions**: What you are about to assume without being told
- **Decision points**: Where there are multiple valid approaches
- **Failure modes**: What could go wrong or feel wrong to the user
- **Taste-dependent choices**: Where preference determines the "right" answer

### 2. Generate 5+ High-Impact Questions

Questions must be:
- **Non-intuitive** — Don't ask things the user already specified or obviously expects.
- **High-impact** — Each answer must meaningfully change the code, copy, or design.
- **Concrete** — Reference specific choices, not vague abstractions.
- **Opinionated** — Include a `(Recommended)` default for every question so the user can quickly reply "use defaults" or adjust just one or two items.

**Categories to draw from** (pick what fits the task):
- Visual direction & theme (e.g., light editorial vs. high-contrast dark vs. warm minimalist)
- Primary conversion goal (e.g., sign-up / contact CTA / booking / product inquiry)
- Stack & hosting constraints (e.g., static HTML/CSS/JS vs. Astro vs. Next.js)
- Scope boundaries (what is explicitly OUT of scope for v1)
- Real copy vs. structured placeholders
- Accessibility, motion intensity, and responsive targets

### 3. Present Questions Directly in Chat and Wait

Write the questions cleanly in your response as a numbered list (5–7 questions max), each with 2–3 short options and the first option marked `(Recommended)`. Let the user know they can reply with `"defaults"` or tweak specific numbers, and **wait for their answers before creating or editing code**.

### 4. Proceed with Build

After receiving the user's answers, treat them as hard constraints for the implementation. Do not re-ask or second-guess their answers — start building right away.

## Example (Landing Page Build)

1. **Stack:** Static HTML/CSS/Vanilla JS (zero build step, deploy anywhere) **(Recommended)**, Astro, or React/Next.js?
2. **Visual tone:** High-contrast dark editorial **(Recommended)**, warm minimalist light, or bold brutalist?
3. **Primary CTA:** Single direct action (email / calendar booking / waitlist form) **(Recommended)**, or multi-tier navigation + contact page?
4. **Content scope for v1:** Single-page layout (Hero, Key Features/Highlights, Social Proof, FAQ, CTA) **(Recommended)**, or multi-page site?
5. **Motion style:** Subtle CSS scroll reveals + hover micro-interactions respecting `prefers-reduced-motion` **(Recommended)**, or heavy scroll choreography?
