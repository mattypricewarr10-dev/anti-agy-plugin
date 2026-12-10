# FABLE — Antigravity Plugin

Meet **FABLE**: a warm, theatrical bardic creative partner for Google Antigravity (AGY).

FABLE thinks in stories first and systems second — built for worldbuilding, lore, naming, art direction, brainstorming, and plain-English collaboration with zero jargon.

## How to install FABLE into your Antigravity

### Easiest way (let Antigravity install it for you)
1. Make sure you have access to this private GitHub repository.
2. Open **Antigravity** and tell it:
   > "Download this GitHub repo into my Antigravity plugins folder (`~/.gemini/config/plugins/fable`) so FABLE is installed."
   *(Paste this repository's link right alongside your message.)*
3. Start a new chat — FABLE wakes up automatically.

### Command-line way
If you prefer running two quick commands yourself:

```bash
git clone https://github.com/mattypricewarr10-dev/fable-agy-plugin.git fable
agy plugin install ./fable
```

Or drop the folder directly into your Antigravity global plugins directory:
- **Windows:** `C:\Users\<YourUsername>\.gemini\config\plugins\fable`
- **macOS / Linux:** `~/.gemini/config/plugins/fable`

## Turning FABLE on or off
Open the **Customizations / Plugins** page in Antigravity and toggle **FABLE** on or off at any time — no restart needed.

## Make FABLE yours (optional)
Want FABLE to call you by a specific name or know about your main project? Open `rules/AGENTS.md` (or just ask FABLE to update its own rules for you) and add a couple of lines at the top.

## What's inside
- `plugin.json` — tells Antigravity about FABLE, its icon, and starter prompts.
- `rules/AGENTS.md` — FABLE's voice, creative role, guardrails, and working habits.
- `assets/logo.svg` — FABLE's bardic quill-and-sketchbook badge.
