---
name: agent-review
description: Run a three-phase Implement -> Review -> Resolve quality check on modified code files to catch bugs, responsive/accessibility gaps, dead code, and security issues.
---

# Agent Review (Implement -> Review -> Resolve)

## When to Use

After completing any non-trivial implementation, landing page build, refactor, or feature. Skip for single-line typo/config fixes.

## Process

### Phase 1: Implement
Complete the implementation normally and verify any build/test commands run cleanly.

### Phase 2: Review (Fresh-Eyes Audit)
Switch into an adversarial reviewer mindset with zero sunk-cost bias. Read every changed/created file **fresh from disk** (never review from memory) and inspect for:

1. **Correctness & Runtime Behavior**
   - HTML semantics, broken relative asset/CSS/JS paths, invalid anchor IDs
   - JavaScript runtime errors, race conditions, null/missing DOM element guards
   - CSS layout issues (horizontal overflow on mobile `375px`, overlapping fixed headers, clipped text)
2. **Edge Cases & Accessibility**
   - Empty or unusually long strings in cards/headers
   - Contrast ratios, keyboard navigation (`:focus-visible`), `alt` attributes, `aria-label` on icon buttons, `prefers-reduced-motion` support
   - Form / contact link fallback (`mailto:`, validation, disabled states)
3. **Simplification**
   - Unused CSS rules, dead JS variables/functions, duplicated markup or helper logic
4. **Security**
   - XSS risks (`innerHTML` with untrusted input), `target="_blank"` missing `rel="noopener noreferrer"`, hardcoded secrets or API keys

If subagents are available in your environment, you may delegate this review to a read-only reviewer subagent (listing the exact changed file paths); otherwise perform this read-from-disk audit yourself.

For each issue found, record:
- File and line number
- Category (`correctness` / `edge-case` / `accessibility` / `simplification` / `security`)
- What is wrong
- Concrete fix

If the code is clean, state `"No issues found"` — do not invent nitpicks.

### Phase 3: Resolve
- Apply fixes directly for every confirmed issue.
- Re-read every modified file and re-run your build/lint/preview verification after applying fixes to confirm nothing broke.
- Complete one review cycle; do not loop endlessly.
