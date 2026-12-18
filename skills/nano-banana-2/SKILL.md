---
name: nano-banana-2
description: Generate hyper-realistic, highly controlled images (portraits, product/object shots, infographic flat-lays) using Nano Banana 2 via structured JSON prompting and Kie.ai scripts.
---

# Nano Banana 2 Image Generation Master

## Goal
Provide a standardized, highly controlled method for generating realistic images using Nano Banana 2. By strictly enforcing a structured JSON parameter schema, this skill neutralizes model biases (over-smoothing, dataset-averaging, or glossy "plastic AI" styling) to produce raw, unretouched, realistic outputs suitable for hero visuals, product shots, or editorial scenes.

## Execution Options
- **Via Kie.ai Python pipeline:** Run `scripts/generate_kie.py` with `KIE_API_KEY` set in `.env`.
- **Via an image-generation tool (if configured):** Pass the compiled JSON string prompt directly to your image generation tool.

## Core Schema Structure
When constructing a prompt, use the following JSON schema as the foundation and fill string values with microscopic detail:

```json
{
  "task": "string - High-level goal (e.g., 'editorial_portrait', 'single_macro_object')",
  "output": {
    "type": "string - e.g., 'single_image', '4-panel_collage'",
    "layout": "string - e.g., '1x1', '2x2_grid', 'side-by-side'",
    "aspect_ratio": "string - e.g., '3:4', '16:9', '4:5'",
    "resolution": "string - e.g., 'ultra_high', 'medium_low'",
    "camera_style": "string - e.g., 'professional_dslr', 'smartphone_front_camera'"
  },
  "image_quality_simulation": {
    "sharpness": "string - e.g., 'tack_sharp', 'slightly_soft_edges'",
    "noise": "string - e.g., 'unfiltered_sensor_grain', 'visible_film_grain', 'clean_digital'",
    "compression_artifacts": "boolean",
    "dynamic_range": "string - e.g., 'limited', 'hdr_capable'",
    "white_balance": "string - e.g., 'slightly_warm', 'cool_fluorescent'",
    "lens_imperfections": [
      "subtle chromatic aberration",
      "minor lens distortion",
      "vignetting"
    ]
  },
  "subject": {
    "type": "string - e.g., 'human_portrait', 'nature_macro', 'infographic_flatlay'",
    "human_details": {
      "//": "Use ONLY for human subjects",
      "identity": "string",
      "appearance": "string - Extremely specific (e.g., visible pores, mild redness)",
      "outfit": "string"
    },
    "object_or_nature_details": {
      "//": "Use for non-human subjects",
      "material_or_texture": "string - e.g., 'brushed aluminum', 'matte anodized steel'",
      "wear_and_tear": "string - e.g., 'subtle micro-scratches on anodized finish'",
      "typography": "string - e.g., 'clean sans-serif overlaid text, perfectly legible'"
    }
  },
  "environment": {
    "location": "string",
    "background": "string",
    "lighting": {
      "type": "string - e.g., 'soft north-facing window light', 'natural golden hour'",
      "quality": "string - e.g., 'uneven, realistic, non-studio', 'high-contrast editorial'"
    }
  },
  "explicit_restrictions": {
    "no_professional_retouching": true,
    "no_studio_lighting": true,
    "no_ai_beauty_filters": true,
    "no_high_end_camera_look": false
  },
  "negative_prompt": {
    "forbidden_elements": [
      "anatomy normalization",
      "body proportion averaging",
      "beautification filters",
      "skin smoothing",
      "plastic skin",
      "airbrushed texture",
      "stylized realism"
    ]
  }
}
```

## Dense Narrative Format (Optimized for Kie.ai Script)
When executing API calls via `scripts/generate_kie.py`, save a JSON file matching this format:

```json
{
  "prompt": "string - Dense, ultra-descriptive narrative using camera math (85mm lens, f/1.8, ISO 200), natural imperfections (visible pores, subtle texture), lighting behavior, and direct negative commands (Do not beautify or alter facial features).",
  "negative_prompt": "string - Comma-separated realism blockers (no plastic skin, no CGI).",
  "image_input": [],
  "api_parameters": {
    "google_search": false,
    "resolution": "1K",
    "output_format": "jpg",
    "aspect_ratio": "4:5"
  },
  "settings": {
    "resolution": "1K",
    "style": "documentary realism",
    "lighting": "soft directional window light",
    "camera_angle": "eye-level medium portrait",
    "depth_of_field": "shallow depth of field",
    "quality": "high detail, unretouched texture"
  }
}
```

## Best Practices
1. **Camera Mathematics:** Always define exact focal length, aperture, and ISO (e.g., `85mm lens, f/2.0, ISO 200`).
2. **Explicit Imperfections:** Dictate subtle physical textures (`visible pores`, `subtle scuffs on matte aluminum`).
3. **Direct Commands:** Include imperative negative commands inside the prompt (`Do not beautify or smooth skin texture`).
4. **Lighting Behavior:** Describe what the light does (`soft side light casting gentle falloff across surface`).
5. **Avoid Over-Degradation:** Keep ISO below 800 in complex dark scenes so the model does not fall back to illustration biases.

## Master Reference Guide
See [Master Prompt Reference Guide](master_prompt_reference.md) in this skill directory for the full schema breakdown and multi-panel grid structure.

## Execution via Kie.ai (Python Workflow)

**Prerequisites:**
1. Create `.env` in this skill's root directory (next to `SKILL.md`) containing: `KIE_API_KEY="your_key"`.
2. Save your JSON prompt file matching the **Dense Narrative Format** (e.g., `prompts/hero.json`).
3. Python `requests` installed.

**Run:**
```bash
python .agents/skills/nano-banana-2/scripts/generate_kie.py prompts/hero.json images/hero.jpg "16:9"
```
*(Or run `scripts/get_kie_image.py <taskId> <output_file>` if you need to fetch an existing Kie.ai task result.)*
