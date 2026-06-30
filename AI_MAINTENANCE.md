# AI Maintenance Notes

## Repository intent

- `homepage-legacy`
  - This branch preserves the original single-file homepage layout and styling.
  - Use this branch when the goal is to restore, reference, or lightly patch the original website.
  - Avoid redesign work here unless the user explicitly asks to update the legacy version.

- `main`
  - This branch is the active branch for the redesigned homepage.
  - New visual updates, content edits, and deployment work should normally happen on `main`.

## Current structure on this branch

- `index.html`
  - Original static site implementation.
  - Single-file HTML with inline CSS and inline JavaScript.
  - Sections include company intro, services, courses, registration form, contact, and footer.

- `README.md`
  - Minimal repository description.

## Editing rules for AI agents

- Treat this branch as a preservation branch.
- Prefer minimal edits.
- Do not replace the legacy layout with the redesigned layout on this branch.
- If the user asks for a new design direction, switch to `main` unless they explicitly want the legacy branch updated.
- Before large changes, inspect `git branch --show-current` and confirm whether you are on `homepage-legacy` or `main`.

## Deployment guidance

- Assume `main` is the branch intended for production unless the user explicitly says otherwise.
- Do not deploy `homepage-legacy` by default.
- If a rollback is requested:
  1. Compare `homepage-legacy` and `main`.
  2. Restore only the files the user wants, or switch deployment target to the legacy branch if their hosting supports branch-based publishing.

## Recovery shortcuts

- View branch difference:
  - `git diff homepage-legacy..main`

- Restore legacy homepage file into current branch:
  - `git checkout homepage-legacy -- index.html`

- Restore redesigned homepage file from main:
  - `git checkout main -- index.html`
