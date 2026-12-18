---
name: diagram-generator
description: Generate clean hand-drawn whiteboard-style PNG diagrams from text descriptions using Gemini Flash. Use when creating architecture visuals, process flows, or explanatory illustrations.
---

# Diagram Generator — Hand-Drawn Style

## Goal
Generate clean, hand-drawn style diagrams from natural language descriptions. Output looks like a whiteboard sketch — pastel rounded rectangles, simple line-art icons, thin arrows, and clean labels on a white background.

## Usage

```bash
python .agents/skills/diagram-generator/scripts/generate_diagram.py "description of diagram" --aspect 16:9
```

*(If installed globally, replace `.agents/skills/` with `~/.agents/skills/`.)*

### Options
- `--aspect` — Aspect ratio (default: `16:9`)
- `--output` / `-o` — Custom output path (default: `.tmp/diagrams/TIMESTAMP_SLUG.png`)

### Examples
```bash
# Hub and spoke diagram
python .agents/skills/diagram-generator/scripts/generate_diagram.py "Modular architecture: central hub with 5 spokes"

# Pipeline flow
python .agents/skills/diagram-generator/scripts/generate_diagram.py "Workflow pipeline: input -> transform -> publish" --aspect 16:9

# Custom output path
python .agents/skills/diagram-generator/scripts/generate_diagram.py "Event-driven webhook flow" -o ./assets/diagram.png
```

## Environment
Requires in `.env`:
```env
NANO_BANANA_API_KEY=your_gemini_api_key
```

Requires Python packages: `google-genai`, `python-dotenv`.

## Output
- Default location: `.tmp/diagrams/` (relative to the skill directory) unless `-o` is specified
- Format: PNG
- Style: Pastel boxes, hand-drawn aesthetic, white background, no photorealistic elements
- Model: `gemini-3.1-flash-image-preview` via `google-genai` SDK
