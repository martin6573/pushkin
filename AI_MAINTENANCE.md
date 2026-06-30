# AI Maintenance Notes

## Branch roles

- `main`
  - Active production branch.
  - This branch contains the current redesigned homepage.
  - New content edits, UI refinements, and deployment work should usually happen here.

- `homepage-legacy`
  - Preservation branch for the original homepage.
  - Use it when the user wants to restore or reference the original version.
  - Avoid redesign work there unless the user explicitly asks for legacy updates.

## Current structure on main

- `index.html`
  - Main entry page.
  - Mixed structure:
    - content before `#services` intentionally keeps the legacy layout shape with updated styling
    - content from `#services` onward uses the newer redesign system
  - Registration flow is still handled in the same file with inline JavaScript.

- `assets/pushkin-logo.svg`
  - Generated logo asset kept in the repo.
  - It is currently not used in the active `main` layout because the top section was reverted to the legacy structure.
  - Keep it unless the user explicitly asks to delete unused assets.

- `AI_MAINTENANCE.md`
  - This file.

## Editing rules for AI agents

- Check the current branch before large edits:
  - `git branch --show-current`

- If the request mentions:
  - "restore old version", "original version", or "legacy":
    - inspect `homepage-legacy`
  - "current site", "deploy", "latest design", or "new version":
    - work on `main`

- Preserve the split intentionally present on `main`:
  - pre-`Services`: legacy layout structure
  - `Services` and after: redesigned visual system

- Do not delete `homepage-legacy` or force-reset it.

## Deployment guidance

- Default production target: `main`
- Legacy branch should not be deployed unless the user explicitly requests a rollback.

## Recovery shortcuts

- Compare current production with legacy:
  - `git diff homepage-legacy..main`

- Restore old homepage file into current branch:
  - `git checkout homepage-legacy -- index.html`

- Restore current production homepage file from main:
  - `git checkout main -- index.html`
