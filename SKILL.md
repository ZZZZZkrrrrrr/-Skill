---
name: jianying-insurance-skill
description: "Create, migrate, package, and quality-check Jianying/CapCut desktop draft projects for insurance/finance IP short videos. Use when the user asks for insurance-themed video editing, policy/beneficiary/claims script-to-draft workflows, Jianying template migration packs, semantic Chinese subtitles, short two-line titles, matching case visuals, batch draft generation, or preparing a reusable editing skill/plugin for others."
---

# 剪辑保险skill

## Overview

Use this skill to turn insurance/finance short-video material into reusable Jianying/CapCut draft projects or migration packs. Preserve the user's proven template style, keep legal/insurance messaging conservative, and output drafts for manual review unless the user explicitly asks for rendered MP4 exports.

## Workflow

1. Identify the requested job: create a new draft, modify an existing draft, migrate/package a template, batch process source videos, or review a generated draft.
2. Inspect the available files before editing. Prefer the existing Jianying draft structure, JSON fields, media paths, track count, and local naming conventions.
3. Preserve template layout and style. Do not rebuild the project as a simplified timeline when a real template draft is available.
4. Generate short insurance-facing copy: a compact two-line title, readable semantic subtitles, and a non-advisory disclaimer when appropriate.
5. Select visuals by topic, not by cycling arbitrary stock clips. Match policy owner, beneficiary, claims, Hong Kong insurance, trust/inheritance, family, legal, signing, or medical/elder-care themes to the script.
6. Keep every long-running visual/audio/text element aligned to the source video duration.
7. Save outputs as Jianying draft folders or a migration pack, then provide clear manual review/export instructions.

## Draft Editing Rules

- Preserve the source template's canvas, track structure, material references, text style, positions, stickers, BGM, and lower talking-head frame.
- Update only fields needed for the new video: source media, title text, subtitles, visual segments, durations, and manifest notes.
- Make key visual, audio, sticker, title, subtitle, and disclaimer tracks start at `0` unless the template intentionally uses a different nonblack opening.
- Keep the case visual/B-roll area covered for the full source duration. Avoid repeated use of the same visual file in one draft.
- Limit each case visual segment to about 5 seconds or less unless the template's own pacing clearly requires a different cut.
- Write a manifest when generating or packaging drafts. Include source video, template source, selected visuals, duration, fallback choices, and warnings.

## Insurance Copy Rules

- Keep titles short enough to fit template frames. Prefer two lines of 4-10 Chinese characters each.
- Segment subtitles by meaning, not equal character count. Keep professional terms intact, such as `受益人`, `投保人`, `被保险人`, `保险公司`, `保单`, `理赔`, `监护人`, `可保利益`, `资金来源`, `不可撤销受益人`.
- Preserve numbered or marker phrases with the phrase they introduce, such as `一 受益人` instead of putting `一` alone.
- Avoid claims that sound like legal, tax, or investment advice. Use neutral educational phrasing.
- Add or preserve a disclaimer for insurance education videos when the template supports it, for example: `个人经验, 仅供参考 / 不涉及任何投保建议`.

## References

Read these files only when needed:

- `references/jianying-draft-checklist.md`: Use when creating, editing, migrating, or validating Jianying/CapCut draft folders.
- `references/insurance-video-style.md`: Use when writing titles, subtitles, disclaimers, insurance topic classification, and visual-selection guidance.

## Packaging For Others

When packaging the skill or a migration pack for another user:

- Keep the skill lightweight. Do not bundle large `.mp4` assets unless the user explicitly wants a self-contained asset pack.
- Put reusable instructions in `SKILL.md`, detailed guidance in `references/`, deterministic utilities in `scripts/`, and reusable media/templates in `assets/`.
- If publishing through Git, track large `.mp4`, `.mov`, `.wav`, and `.mp3` files with Git LFS.
- Validate the skill before sharing with `quick_validate.py`.

## Verification

Before reporting completion:

- Confirm the output draft or skill folder exists.
- Confirm media files that exceed normal GitHub limits are handled with Git LFS or excluded from the skill package.
- Confirm generated draft durations align with the source video.
- Confirm titles and subtitles fit the template and preserve insurance terms.
- Confirm the final response names the output location and any manual review still needed in Jianying/CapCut.
