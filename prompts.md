## 2026-12-15 16:37 — Clarify prompt environment logging

Update the project agent instructions to require the computer hostname, rather than the repository name, in each prompt log environment field.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:35 — Add folder-index maintenance rule

Create a project-level `AGENTS.md` requiring agents to maintain `docs/folders.md` and the matching README table when website folders or their purposes change.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:33 — Add website folder index

Create a `docs/folders.md` page at the website root that links to every direct website subfolder and describes its purpose.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:27 — Make macOS Jekyll setup persistent

Update local-rendering instructions to persist Homebrew Ruby and RubyGems executable paths and use a single-line macOS serve command to avoid copied backslash errors.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:23 — Enable Markdown page rendering

Add Jekyll front matter and the shared layout to the Markdown pages so they render as HTML alongside the site’s existing HTML pages.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:21 — Add Jekyll theme dependency

Add `jekyll-seo-tag` to the local-rendering installation commands because the configured Leap Day remote theme requires it.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:18 — Fix Homebrew Jekyll PATH instructions

Clarify that Homebrew RubyGems may install the Jekyll executable in a separate `Gem.bindir`, and add that directory to the macOS PATH instructions.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:13 — Add Windows rendering instructions

Extend the README’s local-rendering instructions with RubyInstaller, PowerShell, and Windows build and serve commands.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:13 — Recommend user-managed Ruby

Revise local-rendering instructions to use Homebrew Ruby on macOS and explain how to avoid protected system Ruby gem permissions and unrelated `iStats` warnings.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:06 — Add Jekyll installation troubleshooting

Document the `iStats` native-extension warning and the commands needed to repair the gem before installing Jekyll.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:04 — Document local rendering

Add README instructions for installing the required Jekyll tooling and rendering the site locally from the `docs/` source directory.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:03 — Document website folders

Add a README table of contents describing the purpose of every direct subfolder in the `docs/` website source.

Environment: m4-mini | Agent: Codex

## 2026-12-15 16:02 — Move website source into docs

Refactor the Data Dunkers website so all deployable site content is organized under a `docs/` folder, and update the GitHub Pages build configuration and project documentation accordingly.

Environment: m4-mini | Agent: Codex

## 2026-12-14 23:01 — Analyze GitHub Pages rendering

Determine whether the Data Dunkers site is built from the repository root and explain how GitHub Pages distinguishes Markdown files from prebuilt HTML pages.

Environment: m4-mini | Agent: Codex

Technical context: Inspect the GitHub Pages workflow, Jekyll configuration, layouts, and representative `.md` and `.html` files.
