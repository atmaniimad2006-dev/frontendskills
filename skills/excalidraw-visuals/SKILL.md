---
name: excalidraw-visuals
description: Generate hand-drawn Excalidraw-style PNG diagrams and visual explanations via Kie.ai. Use when someone asks for a hand-drawn visual, PNG diagram, architecture sketch, or "excalidraw image" (not editable .excalidraw files).
---

## Prerequisites

Before running image generation, make sure you have:
1. A kie.ai API key (sign up at https://kie.ai) added to `.env` as `KIE_AI_API_KEY`
2. Node.js 18+ installed
3. The generation script at `scripts/excalidraw-visuals/generate-visual.js`
4. The style reference image at `brand-assets/excalidraw-style-reference.png`

---

Read the full visual specification before building any prompt:
- `style-guide.md` (in this skill's folder) — color system, font spec, shape rules, icon vocabulary, layout templates, text minimization rules

*(Note: For dark-mode `#121212` sketchy visuals, see `SKILL-dark-mode-v2.md` in this folder.)*

---

## Style Prefix (LOCKED)

This exact text is prepended to EVERY prompt. Never modify it per-request.

```text
Excalidraw-style hand-drawn diagram on a clean white background. All text uses neat, consistent architect-style handwriting -- legible, slightly rounded letters with medium stroke weight. Letter sizes are uniform within each label. Titles are bold and larger. Body labels are smaller but equally neat. This is NOT sloppy handwriting -- it looks like a designer wrote it carefully with a thick marker.

Shapes are rounded rectangles with a 2-3px dark gray (#495057) hand-drawn outline and soft pastel fills. Lines and arrows are slightly wobbly and hand-drawn, not ruler-straight. Arrowheads are simple triangles. Nothing is pixel-perfect -- everything has a natural, sketched feel with visible stroke texture.

Color palette: soft blue (#a5d8ff), warm yellow (#ffec99), soft green (#b2f2bb), coral (#ffa8a8), light purple (#d0bfff). All text is dark charcoal (#343a40). All lines and arrows are dark gray (#495057). Background is always clean white.

People are simple stick figures with round heads, no facial features. AI agents/robots have a round head with two dot eyes and a small antenna. Documents have a folded corner. Gears represent automation. All icons are simple line drawings, not detailed or cartoonish.

Layout is clean and spacious with generous whitespace. Visual hierarchy is clear -- title is largest, labels are short (max 3 words each). The overall feel is educational, friendly, and slightly more polished than basic Excalidraw -- colored fills, intentional spacing, consistent sizing, and meaningful color coding elevate it.

Do NOT include: realistic photos, gradients, drop shadows, 3D effects, corporate clip art, stock imagery, dark backgrounds, heavy borders.
```

---

## Step 1: Gather Input

Get from the user:
- What concept or system architecture to visualize
- Any specific elements, steps, or labels to include
- Aspect ratio preference (default: `16:9`)

If the request is vague, ask one clarifying question about what specific angle or flow to show.

## Step 2: Choose a Layout Template

| Template | Best For |
|---|---|
| Left-to-Right Flow | Processes, sequences, transformations |
| Hub and Spoke | Capabilities, features around a central concept |
| Top-to-Bottom Hierarchy | Levels, layers, progressive depth |
| Side-by-Side Comparison | Before/after, old vs new, option A vs B |
| Numbered Steps List | Frameworks, checklists, ordered instructions |
| Cycle / Loop | Feedback loops, iterative processes |

## Step 3: Plan the Text (Minimize It)

1. **Title:** Max 5 words. Prefer 3.
2. **Box labels:** Max 3 words each. Prefer 1-2.
3. **Annotations:** Max 4 words each.
4. **Total word count:** Target under 30 words. Absolute max 50.

**Spelling protection:**
- Flag any word over 8 characters and shorten it
- Use icons instead of words where possible
- Use abbreviations (API, AI, DB, CLI)
- Remove articles and prepositions

## Step 4: Build the Prompt

```text
[STYLE PREFIX]

STYLE REFERENCE: Match the visual style of the reference image exactly -- same font, same shapes, same colors, same level of polish.

Diagram concept: [TITLE -- max 5 words]

Layout: [TEMPLATE NAME] -- [brief spatial description]

Elements (left to right / top to bottom):
1. [Element name] -- [color] fill, [icon if any], label: "[EXACT TEXT]"
2. [Element name] -- [color] fill, [icon if any], label: "[EXACT TEXT]"

Connections:
- Arrow from [1] to [2], label: "[TEXT or none]"

Title at top center, bold and large: "[EXACT TITLE TEXT]"
```

**Rules:**
- Be explicit about spatial positions ("on the left", "top center", "bottom right")
- Assign a specific color from the palette to every filled element
- Name every element and its exact label text
- Describe connections/arrows with direction

## Step 5: Assign Colors by Meaning

- **Flows:** Blue (input) -> Yellow (process) -> Green (output)
- **Comparisons:** Coral (old/bad/slow) vs Green (new/good/fast)
- **Hub and spoke:** Blue center, mixed colors for spokes
- **Hierarchies:** Blue (top) -> Yellow (middle) -> Green (bottom)
- **Lists/grids:** Alternate colors row by row

Never leave color choice to the model. Always specify.

## Step 6: Generate the Image

**Always include the style reference image:**

```bash
node .agents/skills/excalidraw-visuals/scripts/excalidraw-visuals/generate-visual.js "<FULL_PROMPT>" "projects/excalidraw-visuals/[YYYY-MM-DD]-[slug].png" "[ASPECT_RATIO]" --input ".agents/skills/excalidraw-visuals/brand-assets/excalidraw-style-reference.png"
```

*(Note: `generate-visual.js` resolves `.env` from two directories above the script, so keep `.env` inside the `excalidraw-visuals/` folder or copy `scripts/` and `brand-assets/` to your project root as shown in `README.md`.)*

Aspect ratios: `16:9` (default), `1:1`, `4:5`

## Step 7: Present Result

- Show the file path for preview
- One-line summary of what the visual shows
- Ask if adjustments are needed

## File Locations

| What | Path |
|---|---|
| Style guide | `.agents/skills/excalidraw-visuals/style-guide.md` |
| Script | `scripts/excalidraw-visuals/generate-visual.js` |
| Style reference | `brand-assets/excalidraw-style-reference.png` |
| Output | `projects/excalidraw-visuals/` |
| API key | `.env` (`KIE_AI_API_KEY`) |
