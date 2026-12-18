# Excalidraw Visuals Skill

Generate hand-drawn Excalidraw-style PNG diagrams using AI via kie.ai (~$0.02–0.09 per image).

*(Want **Dark Mode `#121212`** sketchy visuals instead of white background? Replace `SKILL.md` with `SKILL-dark-mode-v2.md`.)*

## Setup

### 1. Get your API key
Sign up at [kie.ai](https://kie.ai) and grab your API key from account settings.

### 2. Install into your project
Copy this folder into `.agents/skills/excalidraw-visuals/` (or `~/.agents/skills/excalidraw-visuals/`):

```text
your-project/
├── .agents/
│   └── skills/
│       └── excalidraw-visuals/
│           ├── SKILL.md
│           ├── style-guide.md
│           ├── .env               <-- copy .env.example here and add KIE_AI_API_KEY
│           ├── brand-assets/
│           │   └── excalidraw-style-reference.png
│           └── scripts/
│               └── excalidraw-visuals/
│                   └── generate-visual.js
```

### 3. Add your API key
Copy `.env.example` to `.env` inside `excalidraw-visuals/` (the script resolves `.env` two levels up from `scripts/excalidraw-visuals/generate-visual.js`):

```env
KIE_AI_API_KEY=your-actual-key-here
```

### 4. Make sure Node.js 18+ is installed
The generation script uses built-in Node `https` / `fs` / `path` with zero npm dependencies.

## Usage

Prompt your agent (or invoke `excalidraw-visuals`):
- "Make an excalidraw visual of how the workflow routes data"
- "Excalidraw image showing before vs after comparison"
- "Hand-drawn dark mode diagram of the system architecture"
