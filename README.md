# Groundwork – SillyTavern Simulation Preset (v1.0)

A grounded, character-driven roleplay and world-simulation preset for **SillyTavern**, tuned for **MiMo-V2.6-Pro**, **DeepSeek V4 Pro**, and **Gemini** thinking models.

Built for long-form consistency, believable NPCs, and prefix-cache efficiency—with all UI regexes bundled directly inside the preset JSON.

## Key Features

* **Model-Specific Reasoning & CoT (Depth 0):** Dedicated discipline patches for **MiMo** (anti-overthinking), **DeepSeek V4 Pro**, and **Gemini** (native thinking anchor), paired with **BOLT CoT** (10-task) or **Micro CoT** (6-task).
* **Cache-Safe Swipe Divergence:** Triggers *only* on `swipe` and `regenerate` (Depth 0 / Order 101) for fresh angles and pacing without OOC character flips or prefix-cache breaks on normal turns.
* **Modular `Internal States` HUD & Phone GFX:** Plain-text state blocks and smartphone/screen cards styled live via embedded preset regexes (older state blocks auto-prune at Depth 2).
* **Grounded NPCs & Knowledge Firewall:** Strict `Knows / Blind` isolation, organic group chemistry (no forced analytical-observer contrast), and an AI slop-name ban list for newly generated NPCs.
* **Anti-Slop & 3 Realism Tiers:** Strict prose discipline plus three selectable adult/realism tiers (`Realism Original`, `Intense Phonetic`, and `Freaky Override`).
* **Self-Documenting Toggles:** Every toggle includes a client-side `{{// WHAT | WHY | WHEN/USE}}` comment at the top (zero token cost).

## Quick Setup

1. Download **`Groundwork-v1.0.json`** from this repository and import it into SillyTavern (**Chat Completion Presets**).
2. Make sure **Preset Regexes** are enabled in SillyTavern (all HUD styling, GFX cards, and Context Saver scripts are embedded).
3. **Out-of-the-box defaults** are configured for **MiMo-V2.6-Pro** (`Temp: 0.9`, `Top P: 0.95`, `Reasoning: Max`, `MiMo Thinking` + `BOLT CoT` + `Realism Mode (Original)` + `Swipe Divergence` ON).
   * **DeepSeek V4:** Disable `MiMo Thinking`, enable `DeepSeek V4 Pro Discipline Patch` (and optionally `Realism Mode (Intense Phonetic)`).
   * **Gemini Thinking:** Disable `MiMo Thinking`, `BOLT CoT`, and `Micro CoT`; enable `Gemini Native Thinking Anchor`.

## Companion Extension (Recommended)

If an LLM ever drops or cuts off the bottom `[STATES]` block on a great prose turn (especially MiMo fucks up here often), use the companion **Groundwork – Internal States Fixer** extension to regenerate or repair only the state block in one click:

* **Repository & 1-Click ST Install URL:** `https://github.com/SiccsM240i/st-groundwork-states`
