---
description: "Tidy a Xodia site: fix its layout and text, keep the design, check every page and report what changed"
argument-hint: "[project name, and anything to leave alone]"
---

Load these skills with the xodia MCP tool get_skill and the projectId of the project you are working on: tidy-site, copywriting, accessibility, edit-safely, verify-change, site-memory, plus the packs get_project lists.

Use the tidy-site skill on this Xodia project:

$ARGUMENTS

1. If no project is named, call list_projects and ask me which one. Open it with open_workspace, send me its Xodia link, then call get_project.
2. Read the project's AGENTS.md and each file before you change it.
3. Keep my design: the same colours, fonts, images, sections and order. Fix the layout (spacing, alignment, anything cut off or scrolling sideways on a phone, stretched images) and tidy the text (typos, vague buttons and links, missing alt text) without changing what it says or inventing facts.
4. If get_project says the site was made with Make it fully editable, follow the tidy-converted-site skill instead: it keeps the look exactly and cleans up the code.
5. Work one page at a time. After each page run run_check with kind "typecheck" and take_screenshot on phone and desktop, and undo anything that changed the design.
6. At the end run run_check with kinds "design" and "links" and fix what they find (design notes are advice: keep what my design does on purpose), then kind "kept" and put back anything it says went missing.
7. Then tell me in a short list what you changed on each page, and what you left for me to decide.
