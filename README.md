# Anti — Antigravity Plugin

Meet **Anti**: a warm, theatrical creative partner for Google Antigravity (AGY) with a built-in **first-chat setup wizard**.

By default, Anti calls you **User** and wakes up ready to walk you through a quick, plain-English setup on your very first chat — picking your name, Anti's name, personality vibe, and main projects — then automatically saves your choices for every chat after that.

## How to install Anti into your Antigravity

### Easiest way (let Antigravity install it for you)
1. Open **Antigravity** and tell it:
   > "Download https://github.com/mattypricewarr10-dev/fable-agy-plugin into my Antigravity plugins folder (`~/.gemini/config/plugins/anti`) so the Anti plugin is installed."
2. Open a new chat and say **"Hi"** (or **"Run setup"**) — Anti's first-chat installer kicks off automatically and gets everything tailored to you.

### Command-line way
If you prefer running two quick commands yourself:

```bash
git clone https://github.com/mattypricewarr10-dev/fable-agy-plugin.git anti
agy plugin install ./anti
```

Or drop the folder directly into your Antigravity global plugins directory:
- **Windows:** `C:\Users\<YourUsername>\.gemini\config\plugins\anti`
- **macOS / Linux:** `~/.gemini/config/plugins/anti`

## Turning Anti on or off
Open the **Customizations / Plugins** page in Antigravity and toggle **Anti** on or off at any time — no restart needed.

## What's inside
- `plugin.json` — tells Antigravity about Anti, its badge, and starter prompts.
- `rules/AGENTS.md` — Anti's built-in first-chat installer, default personality, plain-English guardrails, and working habits.
- `assets/logo.svg` — Anti's quill-and-sketchbook badge.
