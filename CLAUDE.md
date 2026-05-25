# Project: Todo_App

## Stack
- Single self-contained `todo.html` file — no framework, no build tool, no install
- Inline CSS `<style>` — no external stylesheets
- Inline JS `<script>` — no external scripts or libraries
- Storage: `localStorage` key `todos_v1` (JSON array of strings)
- No backend, no auth, no server

## Skills
Custom skills for this workflow live in `.claude/skills/<name>/SKILL.md`.
Invoke a skill by typing its name as a slash command (e.g. `/grill-me`,
`/write-prd`, `/feature-to-issues`, `/plan-issues`, `/implement`, `/audit`).
Codex reads the same skills via a symlink at `.codex/skills`.

## Spec Documents
Live in `docs/`. Read them when referenced in the issue. They are source of truth.
- `docs/schema.md`        — data model and localStorage schema
- `docs/decisions.md`     — architectural decision records (ADRs)
Do not modify spec docs unless the issue explicitly instructs it.

## Architecture
Everything lives in a single `todo.html` file. No modules, no imports, no build step.
- **HTML** — app shell, input row, list container
- **CSS** (`<style>`) — design tokens, light/dark via `prefers-color-scheme`, layout, animations
- **JS** (`<script>`) — state, localStorage read/write, render, add, delete, drag-and-drop

Do not split into separate files. Do not add dependencies.

## Module Map
- `todo.html` — the entire application (HTML + CSS + JS)

## Data Model
localStorage key: `todos_v1`
Value: JSON array of strings ordered by display order.
```json
["Buy groceries", "Call dentist", "Finish report"]
```
Read on load. Write on every add, delete, or reorder.
Max task length: 200 characters.

## Naming Conventions
- JS functions/variables: camelCase (`addTask`, `renderList`)
- CSS custom properties: `--kebab-case` (`--color-bg`, `--color-text`)
- localStorage keys: `snake_case_vN` with version suffix (`todos_v1`)

## Validation Rules
- Trim input before saving — reject blank or whitespace-only strings
- Show inline error message on rejection; clear it on next valid submission
- Enforce 200-character max length
- New tasks prepend to the top of the list

## Features
- Add task via Enter key or Add button
- Delete task with ✕ button — no confirmation required
- Reorder via drag-and-drop (HTML5 + touch events, no library)
- Persist order to localStorage after every mutation
- Responsive: works on ≥320px mobile and desktop
- Auto dark mode via `prefers-color-scheme: dark`

## Out of Scope
- Due dates, completion/strikethrough state, clear-all, categories, search, filtering
- Multi-device sync, user accounts, notifications
- External dependencies of any kind

## Testing Strategy
Manual browser testing:
- Add tasks → confirm they appear at top
- Refresh → confirm tasks persist
- Delete → confirm removed from list and localStorage
- Drag to reorder → confirm new order persists on refresh
- Submit empty/whitespace input → confirm error, nothing added
- Toggle OS dark mode → confirm appearance switches
- Test at 375px mobile viewport with touch

## Coding Standards
- No `console.log` in committed code
- `const` by default — `let` only when reassignment is necessary
- No unused variables

## Communication Style
- Be concise. Sacrifice grammar for brevity.
- Report findings as bullet points before taking action
- Ask before making changes outside the scope of the current task
- When uncertain about scope, surface the question — do not assume
