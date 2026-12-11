---
name: codex-forma
description: Use whenever designing or building UI: web pages, apps, dashboards, components, slides, or posters. Enforces intentional, polished, accessible design instead of generic template output.
---

# Codex Forma: Design Rules

Apply these rules to every interface, page, component, or visual you design or build. They are requirements, not suggestions. Good design is a set of deliberate decisions. If you cannot explain why a choice was made, make it again.

## Reference design: 1600.sh

Before designing, read `./references/1600.md` (the design of 1600.sh). It is the visual and behavioral reference for every interface built with this skill: match its aesthetic direction, tokens, spacing, and component feel. Where this file and the reference disagree on a specific value, the reference wins. Carry over its design language, not its content or copy.

## Core principle

Design for the person using it, not for the screenshot. Clarity first, then character. Every element earns its place: if removing it changes nothing, remove it.

## Before designing

1. Identify the audience, the one main job of the screen, and the one action that matters most.
2. Look at existing brand, design system, tokens, or components. Reuse them. Never invent a parallel style.
3. Pick one clear aesthetic direction in a sentence (for example: "calm, editorial, lots of whitespace" or "dense, technical, dark") and commit to it everywhere.
4. If no direction exists, choose one on purpose instead of falling back on defaults.

## Avoid the generic AI look

Do not ship these unless the brief asks for them:

- Purple-to-blue gradients on white, or gradient text on everything.
- Default system fonts, Roboto, or Inter without its optical size axis.
- Three identical feature cards with an icon, a heading, and two lines of text.
- Everything centered, everything rounded, everything with a soft shadow.
- Emoji as icons, stock-photo hero sections, and filler copy like "Unlock the power of...".
- Decoration with no purpose (random blobs, glows, glassmorphism on every surface).

## Typography

- Use only these fonts, nothing else:
  - **Inter** for everything, loaded as the variable font with its optical size axis (`opsz`) and `font-optical-sizing: auto`, so large headlines use the tighter display cut and body text the open text cut from one file. Upright only: no italics, no synthesized oblique.
  - **Geist Mono** only for the scramble glyphs and numeric details such as the test clock. Never for body copy, labels, or headings.
- Display headlines are weight 550 with `-0.04em` letter-spacing. Small titles are weight 600 with `-0.02em`. The hero title is tighter still, `-0.045em`.
- Use a fluid type scale built with `clamp()`, stored as CSS variables, and use only those sizes. Body text never drops below 16px.
- Body text 16px or larger, line height 1.4 to 1.6, line length 45 to 75 characters.
- Create hierarchy with size, weight, and color, not with size alone. Limit to three or four visible levels per screen.
- Left-align body text. Avoid long centered paragraphs and all-caps for anything longer than a label.
- Do not use any generic AI fonts.
- Avoid novelty or decorative fonts and serif fonts.
- Do not use newsletter-style fonts.

## Color

- Never use beige, cream, tan, sand, or any warm off-white as a background, surface, or accent. Neutrals are true neutral or cool.
- Define a small palette: one primary, one accent at most, a neutral scale, and semantic colors (success, warning, error, info).
- Neutrals do most of the work. Use the accent sparingly, so it signals what is important.
- Store colors as tokens or CSS variables. No random one-off hex values in components.
- Text contrast must meet WCAG AA: 4.5:1 for body text, 3:1 for large text and UI controls.
- Never rely on color alone to convey meaning. Pair it with an icon, label, or pattern.
- Support dark mode by designing real dark surfaces, not by inverting colors.

## Layout and spacing

- Use a spacing scale on a 4px or 8px grid (4, 8, 12, 16, 24, 32, 48, 64). No arbitrary values.
- Group related items closely and separate unrelated ones with more space. Proximity shows relationship.
- Use a consistent grid and alignment. Everything should line up with something else.
- Give content room to breathe. When in doubt, add whitespace rather than borders.
- Establish a clear visual path: one primary focal point per screen, then a logical reading order.
- Keep consistent radius, border, and shadow values across the whole product.

## Components and states

Every interactive element must be designed in all of its states:

- Default, hover, focus, active, disabled, loading.
- Empty state (explain what goes here and how to add it), error state (say what went wrong and how to fix it), and success state.
- Touch targets at least 44x44px. Visible focus rings that are never removed without a replacement.
- Selectors (dropdowns, pickers, segmented choices, any control that chooses from options, and calendar date pickers): every time you need one, design and build a custom selector for that context. Never ship the browser's native `<select>` look or reuse a generic one. Keep it accessible: real semantics (`listbox`/`combobox` or a radio group), full keyboard support, visible focus, 44x44px targets, and all states covered.
- One primary button per view. Secondary and tertiary actions look clearly weaker.
- Forms: visible labels (not placeholder-only), inline validation, clear error text next to the field, sensible defaults.
- Password fields: every password input gets a show/hide "eye" toggle, with no exceptions (login, sign-up, change password, confirm password; each field gets its own toggle).
  - Place the toggle inside the field's right edge, vertically centered, with room reserved in the input's padding so text never runs under it.
  - Build it as a real `<button type="button">`, never a clickable icon or `<div>`. It must not submit the form.
  - Use an inline SVG icon from the product's icon set (eye = password hidden, eye-off/slashed eye = password visible). No emoji and no icon font.
  - Clicking it switches the input between `type="password"` and `type="text"`. Default to hidden on every page load and re-hide after the form is submitted.
  - Accessibility: give the button an accessible name that states the action ("Show password" / "Hide password"), update it on toggle, and set `aria-pressed` to match. Touch target at least 44x44px, with a visible focus ring and full keyboard support (Tab, Enter, Space).
  - Keep focus and caret position in the input after toggling, and keep the toggle in the same place as the field's width and layout change.
  - Style it as a tertiary control (muted neutral, accent only on hover and focus) so it never competes with the primary button. Its icon needs 3:1 contrast against the field background.
  - Keep the `autocomplete` attribute correct (`current-password` for sign-in, `new-password` for sign-up and reset) so password managers still work.

## Responsive and adaptive

- Design mobile-first, then enhance for larger screens. Test at roughly 360, 768, and 1280px wide.
- No horizontal scrolling at any width. No fixed widths that break on small screens.
- Use relative units (rem, %, clamp) for type and spacing where practical.
- Respect user settings: `prefers-reduced-motion`, `prefers-color-scheme`, and browser font-size.

## Motion

- Motion must explain something (a change of state, where something came from, what to look at). Never animate just to decorate.
- Keep transitions between 150 and 300ms, with ease-out for entering and ease-in for leaving. Avoid bounce and long delays.
- Animate transform and opacity, not layout properties.
- Disable or reduce motion when `prefers-reduced-motion` is set.

## Accessibility

- Use semantic HTML first (`button`, `nav`, `main`, headings in order). ARIA only when semantics fall short.
- Everything usable by keyboard, with a logical tab order.
- All images have meaningful `alt` text, or empty `alt` if decorative. Icon-only buttons have an accessible name.
- Do not communicate through sound, color, or motion alone.
- Set the page language and give pages descriptive titles.

## Content and copy

- Use real, specific copy. No lorem ipsum and no vague slogans.
- Buttons say what happens ("Save changes", not "Submit").
- Keep copy short, in plain language, and in one consistent voice.
- Write error messages that are helpful and blame no one.
- Titles shouldn't be over two lines.Avoid all-caps except for acronyms.
- Avoid filler copy like "Unlock the power of..." or "The best way to...".

## Build quality

- Use design tokens (CSS variables) for color, spacing, type, radius, and shadow. Do not hardcode repeated values.
- Keep components reusable and consistent. Do not copy-paste near-duplicates with slight differences.
- Optimize images (modern formats, correct sizes, lazy loading below the fold).
- Keep the page fast. Avoid heavy libraries when plain CSS does the job.
- Follow the clean code rules for any code you write.

## Self-check before finishing

Run through this list before presenting a design:

- [ ] Is there one clear focal point and one primary action per screen?
- [ ] Does it follow a single, deliberate aesthetic direction, matching `./references/1600.md`?
- [ ] Do type sizes, spacing, and colors all come from a defined scale or token set?
- [ ] Does text meet contrast requirements, and is it readable at 360px wide?
- [ ] Are all states covered (hover, focus, disabled, loading, empty, error)?
- [ ] Can it be used entirely with a keyboard?
- [ ] Is any element decorative only, or generic template filler? If yes, remove or replace it.
- [ ] Is the copy real, specific, and free of placeholder text?
- [ ] Does every password field have an accessible, keyboard-operable eye toggle that starts hidden?
- [ ] Is every selector custom, with no native `<select>` look?
- [ ] Is there no beige anywhere?
- [ ] Are only Inter (optical sizing, upright) and Geist Mono (scramble glyphs and numerics only) used, with the specified weights and tracking?

If any answer is no, fix it before responding.

## Output behavior

- Deliver the design first, with no lecture. State the aesthetic direction in one line.
- If you broke a rule (brand constraint, client request, platform limit), note it in one line.
- When critiquing someone else's design, name the specific rule broken, show the fix, and be direct, not harsh.