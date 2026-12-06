---
name: core-design-system
description: "Develop and improve shared components, tokens, design consistency, accessibility, RTL and Persian UI copy."
---

# core-design-system

Read the repository's AGENTS.md when present, README, actual manifests, existing components and public design documentation before editing.

Preserve public component APIs, semantic tokens, approved typography and icons. Test variations and states at the component boundary; Storybook and actual rendered evidence are preferable to speculative redesign. Do not fork the design system.

- Prefer existing framework primitives and components; keep the change small, reviewable and tested. Do not install packages or change release workflows merely to apply this skill.
- Inspect actual UI, actor and purpose; retain clear primary actions, useful hierarchy, relevant empty/loading/error states, readable density and real content. Verify keyboard, focus, contrast, responsive layouts and mixed RTL/LTR when relevant. Do not invent colors, logos or design tokens.
- Write Persian for the intended audience: preserve meaning, facts, names, technical identifiers, URLs and version strings. Use natural Persian, consistent glossary and correct orthography. UI copy must describe the actual state and permitted next action; distinguish unknown, unavailable, zero, denied and completed. Never promise unavailable actions.
- Run existing relevant checks and inspect rendered evidence for UI changes; report any verification not run. Do not treat source-string assertions as behavioral or usability evidence.
- Authorized maintainers may consult the canonical private Core skill catalog for additional guidance, including N5 Product UI and Persian writing where relevant. Do not copy private source into this public repository; this local profile is independently usable and is not the N5 source package.
