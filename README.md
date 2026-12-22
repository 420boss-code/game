# Sparkforge

A tiny browser game lab with a prompt-to-game starter generator, editable Sprout code, and a playable canvas preview.

## Run

Open `index.html` in a modern browser. No build step or account is required.

## Sprout starter language

Sprout combines Python-like game rules, Minecraft-style `/setblock`, `/spawn`, and `/give` commands, plus Rust-inspired typed values such as `let goal: u32 = 5`. The current prototype interprets a small set of these rules in the browser and supports fox, frog, and robot collect/dodge game templates.

The prompt generator is rule-based in this prototype; it does not call a hosted AI model. The starter sprite pool uses Twemoji graphics under CC BY 4.0, with system emoji as an offline fallback.
