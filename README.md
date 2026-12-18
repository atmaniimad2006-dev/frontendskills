# Frontend & Landing Page Skills

A curated collection of modular agent skills (`SKILL.md`) selected and organized for designing and building high-craft landing pages and web interfaces.

> **Start with `skills/frontend-design/`** — that is the core frontend design and UI implementation skill.

---

## Included Skills

```text
frontendskills/
├── README.md
└── skills/
    ├── frontend-design/       # Core UI, typography, color, layout & motion guidelines
    ├── reverse-prompt/        # Clarifying questions workflow before starting a build
    ├── prompt-contract/       # Structured GOAL / CONSTRAINTS / FORMAT / FAILURE spec
    ├── agent-review/          # Implement -> Review -> Resolve QA audit
    ├── excalidraw-diagram/    # Editable .excalidraw architecture & flow diagrams
    ├── excalidraw-visuals/    # Hand-drawn style PNG visuals (light & dark mode)
    ├── diagram-generator/     # Whiteboard-style PNG diagrams
    └── nano-banana-2/         # Structured JSON prompting for realistic imagery
```

### Skill Overview

| Skill | Role | Extra Requirements |
|---|---|---|
| **`frontend-design`** | Distinctive typography, color palettes, spatial layouts, motion, and production HTML/CSS/JS or component code | None |
| **`reverse-prompt`** | Surfaces key scope, layout, and style choices with 5+ targeted questions before coding | None |
| **`prompt-contract`** | Defines explicit success criteria, hard limits, deliverables, and failure checks | None |
| **`agent-review`** | Fresh-eyes quality pass covering bugs, responsiveness, accessibility, simplification, and security | None |
| **`excalidraw-diagram`** | Generates editable `.excalidraw` JSON diagrams (open/export at excalidraw.com) | None |
| **`excalidraw-visuals`** | Generates hand-drawn PNG diagrams (includes light and `#121212` dark mode prompts) | Node.js 18+ & `KIE_AI_API_KEY` in `.env` |
| **`diagram-generator`** | Generates clean whiteboard-sketch PNG diagrams via Gemini Flash | Python (`google-genai`, `python-dotenv`) & `NANO_BANANA_API_KEY` in `.env` |
| **`nano-banana-2`** | Parameterized JSON prompts for photorealistic hero visuals, objects, and scenes | Python (`requests`) & `KIE_API_KEY` in `.env` (or an image-gen tool) |

---

## Installation

Each folder inside `skills/` follows the standard `SKILL.md` directory format. Copy the skill folders you need into your project's `.agents/skills/` directory (or your global `~/.agents/skills/` folder):

**macOS / Linux:**
```bash
mkdir -p .agents/skills
cp -R skills/frontend-design .agents/skills/
```
*(Or copy all skills with `cp -R skills/* .agents/skills/`.)*

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path ".agents\skills" | Out-Null
Copy-Item -Recurse -Force ".\skills\frontend-design" ".agents\skills\"
```

---

## Recommended Workflow

1. **Plan (optional):** Run `reverse-prompt` and/or `prompt-contract` to lock down design tone, sections, stack, and quality constraints.
2. **Build:** Use `frontend-design` to implement the landing page layout, typography, styling, and interactions.
3. **Visuals (optional):** Add custom diagrams (`excalidraw-diagram`, `excalidraw-visuals`, `diagram-generator`) or bespoke imagery (`nano-banana-2`).
4. **Verify:** Run `agent-review` to catch layout overflow, contrast/accessibility issues, dead code, or security bugs.
