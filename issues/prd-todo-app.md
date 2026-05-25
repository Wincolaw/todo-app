# PRD: Simple To-Do App

## Problem
Users need a fast, friction-free way to capture and manage tasks without signing up for an account, installing an app, or relying on a backend. Existing tools are often over-engineered for simple personal task tracking.

## Solution
A single self-contained HTML file with inline CSS and JS. Opens in any browser, no install required. Tasks are stored in localStorage and persist across page refreshes on the same device/browser.

## User Stories
- As a user, I can type a task and add it by pressing Enter or clicking the Add button.
- As a user, I can delete any task with a single tap/click, no confirmation required.
- As a user, I can drag tasks to reorder them by priority.
- As a user, my tasks persist when I close and reopen the browser tab.
- As a user, the app automatically switches between light and dark mode based on my system setting.

## Acceptance Criteria
- [ ] Input is trimmed before saving; blank input is rejected with an inline error message.
- [ ] New tasks are prepended to the top of the list.
- [ ] Each task has a delete button (✕) that removes it immediately.
- [ ] Tasks can be reordered via drag-and-drop (touch and mouse).
- [ ] Task order is persisted to localStorage after every reorder.
- [ ] App renders correctly on mobile (≥320px) and desktop.
- [ ] Dark mode activates automatically via `prefers-color-scheme: dark`.
- [ ] No external dependencies — everything is inline in one `.html` file.

## Data Model
localStorage key: `todos_v1`
Value: JSON array of strings, ordered by display order.

```json
["Buy groceries", "Call dentist", "Finish report"]
```

Reads on load, writes on every add, delete, or reorder.

## Module Map
Everything lives in a single `todo.html` file:
- **HTML structure** — app shell, input row, list container
- **CSS (inline `<style>`)** — design tokens, light/dark mode via `prefers-color-scheme`, layout, animations
- **JS (inline `<script>`)** — state management, localStorage read/write, render, add, delete, drag-and-drop reorder

## Implementation Decisions
| Decision | Choice | Reason |
|---|---|---|
| Storage | localStorage | No backend, no login, zero setup |
| Persistence scope | Single browser/device | Keeps it a true single HTML file |
| Add position | Prepend to top | Most recent task is immediately visible |
| Reorder mechanism | Native drag-and-drop (HTML5 + touch events) | No library needed |
| Dark mode | `prefers-color-scheme` media query | Automatic, no toggle needed |
| Validation | Trim + non-empty check only | Simple and sufficient |
| Max task length | 200 characters | Prevents UI overflow |

## Out of Scope
- Due dates or deadlines
- Task completion / strikethrough state
- Clear-all button
- Categories or tags
- Search or filtering
- Multi-device sync
- User accounts
- Notifications or reminders

## Testing Strategy
- Open file in browser, add tasks → confirm they appear at top
- Refresh page → confirm tasks persist
- Delete a task → confirm it's removed from list and localStorage
- Drag to reorder → confirm new order persists on refresh
- Submit empty input → confirm error message appears, nothing added
- Submit whitespace-only input → confirm it is rejected
- Toggle OS dark mode → confirm app switches appearance automatically
- Test on mobile viewport (375px) → confirm layout is usable with touch
