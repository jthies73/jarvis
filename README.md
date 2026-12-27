# Jarvis

Setup material for "Jarvis", a personal Telegram assistant on a Raspberry Pi 3.
The Pi runs Hermes Agent (Nous Research) and is set up with Claude Code.

## Contents

| File | What it is |
| --- | --- |
| `jarvis-pi-openrouter.md` | Setup guide, OpenRouter (pay per use) |
| `AGENTS.md` | House rules and how-to cases for Claude Code on your computer (`CLAUDE.md` points to it) |
| `skills/` | Skills for Hermes on the Pi, copied there by hand |
| `jarvis-wizard.sh` | Interactive wizard for the steps that involve secrets. Run it in a separate terminal, never inside Claude Code |

`.jarvis.env` holds personal network details written by the wizard. It is
gitignored and never committed.
