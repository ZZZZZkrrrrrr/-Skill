# Jianying Draft Checklist

Use this checklist when creating, editing, migrating, or reviewing Jianying/CapCut desktop draft projects for insurance short videos.

## Inputs

- Locate the source video, template draft folder, output draft root, and case visual library.
- Inspect the real draft JSON files before changing them. Common files include `draft_content.json`, `template-2.tmp`, `template.json.bak`, `project.json`, and `draft_meta_info.json`.
- Preserve the template's existing media IDs, material schema, text style schema, canvas settings, and track layout wherever possible.

## Timeline Rules

- Preserve the proven template structure. If the source template has a 17-track layout or another known-good layout, keep it.
- Keep a vertical 9:16 canvas unless the user requests a different format.
- Make key visible tracks start at `0` to avoid black first frames.
- Extend main video, B-roll/case visual track, stickers, static text, subtitles, disclaimer, and BGM to the source duration.
- Keep B-roll segments short, usually up to 5 seconds.
- Avoid repeating the same B-roll source file in one draft. If not enough matching clips exist, use the next nearest topic folder and record the fallback.

## File Updates

- Replace the lower talking-head/main video material with the new source video.
- Update duration fields consistently across materials, tracks, segments, speed metadata, and project metadata.
- Save equivalent timeline data back to all files the template expects, such as `draft_content.json`, `template-2.tmp`, and `template.json.bak`.
- Write `automation_manifest.json` with source, duration, title, selected visual files, fallback folders, and checks performed.

## Quality Checks

- Open the generated draft in Jianying/CapCut for manual visual inspection before exporting.
- Confirm no text overlaps the face, subtitles, or bottom safe area.
- Confirm title text fits its frame and does not wrap awkwardly.
- Spot-check the first 20 subtitles for readable semantic cuts.
- Confirm case visuals match the transcript topic and do not feel repetitive.
- Confirm the first frame is not black unless intentionally designed.
