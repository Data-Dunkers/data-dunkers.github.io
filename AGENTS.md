# Project Agent Instructions

## Website structure

- The deployable website source lives in `docs/`.
- In `prompts.md`, use the computer hostname in the `Environment:` field,
  followed by the agent name; do not use the repository or project name.
- Keep [`docs/folders.md`](docs/folders.md) up to date whenever a direct
  subfolder under `docs/` is added, removed, renamed, or changes purpose.
- Keep the matching website-folder table in `README.md` synchronized with
  `docs/folders.md` when the folder inventory or descriptions change.
- HTML pages can be edited directly. Markdown pages must include Jekyll front
  matter, including a layout and title, before their content:

  ```yaml
  ---
  layout: default
  title: Page Title
  ---
  ```

