---
name: examplar
description: >
  Writes and reviews UI-facing copy including labels, buttons, tooltips,
  notifications, and error or success messages. Use whenever generating,
  editing, or reviewing user-interface text.
---

# Examplar: UI Copywriting Guide

## 1. Workflow
1. **Identify Context & Audience:** Determine the UI element type (button, error, tooltip, notification) and whether the user is technical or non-technical.
2. **Draft Copy:** Apply the core rules and context patterns below.
3. **Self-Check:** Verify there are no em-dashes, en-dashes, passive voice, double negatives, or idioms before outputting.

## 2. Core Writing Rules
- **Be concise and direct:** Use short sentences, active voice, and everyday words.
- **Frame positively:** Tell the user what they *can* do rather than what they cannot.
- **Punctuation:** Never use em-dashes (`—`) or en-dashes (`–`). Use hyphens (`-`), commas, or separate sentences instead.
- **Global & accessible:** Avoid idioms, sarcasm, humor, gendered terms, and culturally specific references. Keep structure screen-reader friendly (descriptive labels over generic "Click here").
- **Audience adaptation:** Use plain language by default; include precise technical details only when writing for developer/admin interfaces.

## 3. Patterns by UI Context
- **Buttons & Labels:** Start with a clear action verb describing the exact outcome (e.g., `"Save changes"` instead of `"Submit"`).
- **Error Messages:** State what went wrong and how to fix it without blaming the user.
- **Success Messages:** Confirm the completed action briefly and state the next step if relevant.
- **Instructions & Empty States:** Give short, numbered steps or a single clear prompt to get started.
- **Notifications:** Keep them brief, timely, and actionable.

## 4. Examples

| Context | Avoid | Use Instead |
| :--- | :--- | :--- |
| **Error** | Invalid input—you didn't enter a valid email. | Enter a valid email address (for example, name@domain.com). |
| **Button** | Click here | Export CSV |
| **Success** | Operation completed successfully! | Your profile is updated. |

## 5. Guardrails
- Never use offensive, discriminatory, or insensitive language.
- Never blame the user for system errors or validation failures.
