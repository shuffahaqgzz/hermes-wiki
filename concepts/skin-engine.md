---
title: Skin Engine (Skin/Theme)
created: 2026-04-10
updated: 2026-04-10
type: concept
tags: [cli, theme, customization]
sources: [hermes_cli/skin_engine.py]
confidence: medium

---

# Skin Engine

## Overview

The Hermes CLI visual appearance is entirely YAML-driven. Users can customize colors, spinner animations, and branding text without modifying code.

## Skin File Structure

Skin files are located at `~/.hermes/skins/*.yaml`. All fields are optional; missing values inherit from the `default` skin.

```yaml
name: mytheme
description: Custom theme

colors:
  banner_border: "#CD7F32"     # Banner border
  banner_title: "#FFD700"      # Banner title
  banner_accent: "#FFBF00"     # Section title
  ui_accent: "#FFBF00"         # UI accent color
  ui_ok: "#4caf50"             # succeeds
  ui_error: "#ef5350"          # error
  ui_warn: "#ffa726"           # warning
  prompt: "#FFF8DC"            # Input prompt
  response_border: "#FFD700"   # Response box border

spinner:
  waiting_faces: ["(⚔)", "(⛨)"]
  thinking_faces: ["(⌁)", "(<>)"]
  thinking_verbs: ["forging", "plotting"]
  wings: [["⟪⚔", "⚔⟫"], ["⟪▲", "▲⟫"]]

branding:
  agent_name: "My Agent"
  welcome: "Welcome!"
  goodbye: "Bye! ⚕"
  response_label: " ⚕ Response "
  prompt_symbol: "❯ "
```

## Switching Skins

```bash
/skin mytheme          # Switch within session
hermes config set display.skin mytheme  # Persistent configuration
```

## Each Profile Can Have a Different Skin

Skin files are located in the Profile's `skins/` directory. Different Profiles can use different visual themes.

## Related Pages

- [[configuration-and-profiles]] — Profile system (each Profile has an independent skins directory)
- [[cli-architecture]] — CLI architecture

## Key Source Code

- `hermes_cli/skin_engine.py` — Skin loading, inheritance, rendering
