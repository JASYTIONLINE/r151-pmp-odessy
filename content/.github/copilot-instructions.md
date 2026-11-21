## Brief

This file gives concise, repo-specific instructions for AI coding agents (Copilot/assistants) working on the JasyTI Project PASS PMP content site.

Keep guidance short and actionable. Only change files in `content/` unless asked. This repo is primarily a Markdown content site (no build scripts detected in this workspace).

## Big picture (what to know quickly)

- Content is organized as a static content site under `content/` with numbered top-level portals: `01-welcome`, `02-structured`, `03-case-study`, `04-the-lore-door`, `05-bonus`, `06-music`.
- Pages are Markdown files with YAML front-matter. Front-matter keys are meaningful (examples: `title`, `description`, `date`, `draft`, `tags`, `shortcode`, `enableToc`, `role`, `function`). Example: `02-structured/index.md` and `02-structured/2-lifecycle/index.md`.
- Internal linking uses a mix of relative paths and wiki-style links `[[...]]`. Images often use Obsidian-style embeds `![[image.png]]` or standard markdown `![alt](path)`.
- `draft: true` in front-matter indicates the page should not be published. Preserve the `draft` value unless the user requests publication.

## Authoring conventions (strictly observed)

- Keep front-matter keys intact. Typical minimal set: `title`, `description`, `date`, `draft`, `tags`.
- Files and folders use numeric prefixes for ordering (e.g., `02-structured`, `3-plan`, `10-quiz`). Preserve or update numbering only when explicitly asked.
- Section index pages (`index.md` inside a folder) act as portals and contain links to children. When adding a lesson, update the parent `index.md` and the folder `README.md` if present.
- Use existing link style used in the target file (if it uses `[[...]]`, keep that style for consistency).

## Patterns & examples (copyable)

- Add a new lesson folder: create `02-structured/2-lifecycle/10-new-lesson/` with `index.md` and `README.md` and front-matter. Then add a link in `02-structured/2-lifecycle/index.md`.
- Respect image paths: images are in `assets/images/` or relative subfolders. Example image usage: `![[structured.png]]` or `![diagram](jasytionline.github.io/assets/images/modules/lifecycle.jpg)`.
- Cross-site references sometimes point to the deployed `jasytionline.github.io` location — do not rewrite those unless you're migrating links.

## Publishing / CI / build

- No build or CI config was found in this workspace (no `package.json`, `Dockerfile`, or typical static-site config detected). Before making changes that assume a build step (templating, bundling), ask: “How is this site built/published?”
- Assume the canonical publishing control is the front-matter `draft` flag and manual/CI publishing outside this repo.

## Integration points & external deps

- Images and some links reference `jasytionline.github.io` — those are likely canonical, deployed addresses. Treat them as external references.
- Quizzes and HTML artifacts exist (e.g., `02-structured/10-quiz/quiz-review.html`) — they are standalone artifacts and should be preserved as-is.

## Safe edits and forbidden changes

- Safe: edit text content, fix typos, add examples, update `tags` or `description`, add new lesson files following the naming convention.
- Avoid: renaming or renumbering folders without explicit approval, removing front-matter keys, rewriting global link patterns, or changing deploy-related URLs.

## What to check before submitting a PR

1. Ensure `draft` is set correctly for any new/edited page.
2. Update parent `index.md` pages to include new child links.
3. Keep link style consistent in the edited file (wiki vs inline links).
4. Preserve or copy the front-matter keys from nearby files (use `02-structured/2-lifecycle/index.md` as a template).

## Quick references (files to inspect for patterns)

- `index.md` (root) — home portal and navigation.
- `01-welcome/index.md`, `02-structured/index.md` — examples of portal pages.
- `02-structured/2-lifecycle/index.md` — example of lifecycle module and image linking.
- `content/README.md` — PMO/governance and publishing notes.
- `02-structured/10-quiz/quiz-review.html` — example of non-markdown artifact to preserve.

## If something is missing

- If you need build or CI commands, or if you want to change publish behavior, ask the repository owner for the publishing workflow and CI settings (where the site is deployed from).

---
If you want, I can: (a) update this text after your feedback, (b) scan for more examples, or (c) create a short checklist template for PRs. Which would you prefer?
