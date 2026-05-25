# System Spec: Drag-and-Drop Reorder

> Source: issues/prd-todo-app.md
> Status: draft — confirm all TODOs before /prd-to-epics

## Overview

The drag-and-drop reorder system lets users change the priority order of tasks by
dragging a list item to a new position. It supports both mouse (HTML5 drag-and-drop
API) and touch (touchstart/touchmove/touchend) inputs using no external library.
After a successful drop the new order is immediately persisted to localStorage.

**Actors:**
| Actor | Role |
|---|---|
| User (mouse) | Initiates drag via `mousedown`, guided by HTML5 drag events |
| User (touch) | Initiates drag via `touchstart`, guided by touch events with a ghost element |

---

## State Machine

### States

| State | Description |
|---|---|
| `idle` | No drag in progress. List items are interactive (clickable delete buttons). |
| `pending-touch` | `touchstart` fired but finger has not moved past the threshold yet. Could still become a tap (delete). |
| `dragging` | A drag is actively in progress (mouse or touch). Drop target is tracked. Visual feedback is shown. |

### Mermaid diagram

```mermaid
stateDiagram-v2
    [*] --> idle

    idle --> dragging : dragstart (mouse)\n[list ≥ 2 items]
    idle --> pending_touch : touchstart\n[list ≥ 2 items]

    pending_touch --> idle : touchend / touchcancel\n[below threshold → treat as tap]
    pending_touch --> dragging : touchmove\n[movement > 10 px threshold]

    dragging --> idle : dragend (no drop)\nOR touchcancel\n→ restore visuals only
    dragging --> idle : drop / touchend\n[fromIndex === toIndex]\n→ restore visuals only
    dragging --> idle : drop / touchend\n[fromIndex ≠ toIndex]\n→ reorderTask() + persist() + render()
```

### Transition table

| From | Event | Guard (must be true) | Actions | To |
|---|---|---|---|---|
| `idle` | `dragstart` on item | list has ≥ 2 items | record `dragIndex`; add `.dragging` class to item; set `dataTransfer` | `dragging` |
| `idle` | `touchstart` on item (not ✕ button) | list has ≥ 2 items | record `touchStartY`, `dragIndex` | `pending-touch` |
| `pending-touch` | `touchmove` | `\|deltaY\| > 10px` | `preventDefault()` (stop scroll); create ghost element; add `.dragging` class | `dragging` |
| `pending-touch` | `touchend` / `touchcancel` | below threshold | no state change (treat as tap or cancel) | `idle` |
| `dragging` | `dragover` on item | `overIndex !== dragIndex` | `preventDefault()`; update `dropIndex`; show drop indicator on target | `dragging` |
| `dragging` | `dragleave` from item | | remove drop indicator from that item | `dragging` |
| `dragging` | `touchmove` | | `preventDefault()`; move ghost to finger position; recalculate `dropIndex` from element under point | `dragging` |
| `dragging` | `drop` on item | `dropIndex !== dragIndex` | call `reorderTask(dragIndex, dropIndex)`; `persist()`; `render()` | `idle` |
| `dragging` | `drop` on item | `dropIndex === dragIndex` | remove visual feedback only | `idle` |
| `dragging` | `dragend` (no preceding `drop`) | | remove `.dragging` class and all drop indicators | `idle` |
| `dragging` | `touchend` | `dropIndex !== dragIndex` AND target valid | remove ghost; call `reorderTask(dragIndex, dropIndex)`; `persist()`; `render()` | `idle` |
| `dragging` | `touchend` | `dropIndex === dragIndex` OR no valid target | remove ghost; restore visuals only | `idle` |
| `dragging` | `touchcancel` | | remove ghost; restore all visuals | `idle` |

### Terminal states

`idle` is the only resting state. All drag paths (success, same-position, cancel, interrupt)
return unconditionally to `idle`. There is no persistent "dragging" state across renders.

---

## Business Rules and Invariants

### Hard invariants (never violate)

- **INV-001:** `state.todos` in memory must equal `localStorage.getItem("todos_v1")` immediately after any completed drop.
- **INV-002:** After every `render()` call, every drag/touch event listener is re-attached fresh — listeners are never stale references to old DOM nodes.
- **INV-003:** `dragIndex` and `dropIndex` are always valid indices into `state.todos` at the time `reorderTask()` is called.

### Business rules

| Rule ID | Rule | Enforced at | Error if violated |
|---|---|---|---|
| BR-001 | Drop at same position (`fromIndex === toIndex`) is a no-op — do not call `persist()` or `render()` | drop/touchend handler | n/a (silent no-op) |
| BR-002 | Touch drag must call `event.preventDefault()` during `touchmove` to suppress native page scroll | touchmove handler | Page scroll during drag |
| BR-003 | Tapping the ✕ delete button must never initiate a drag | touchstart handler | check `event.target.closest('.delete-btn')` and skip drag setup |
| BR-004 | Ghost element must always be removed from the DOM before `render()` is called | touchend / touchcancel handler | Ghost persists after render |
| BR-005 | Mouse drag ghost (browser-native) requires no manual cleanup — `dragend` always fires | dragend handler | n/a (browser handles it) |
| BR-006 | Dragging is disabled when the list has fewer than 2 items | dragstart / touchstart guard | n/a (silently skip) |

### Computed values

| Value | How calculated | When recalculated |
|---|---|---|
| `dropIndex` (mouse) | Index of the list item currently under the pointer, from `dragover` event target | Every `dragover` event |
| `dropIndex` (touch) | `document.elementFromPoint(touch.clientX, touch.clientY)` → find ancestor `[data-index]` | Every `touchmove` event |
| Ghost position (touch) | `ghost.style.top = touch.clientY + scrollY - offsetY` | Every `touchmove` event |

---

## Sequence Diagrams

### Happy path — mouse drag, different position

```mermaid
sequenceDiagram
    actor User
    participant DOM
    participant JS

    User->>DOM: mousedown + dragstart on item[2]
    DOM->>JS: dragstart event
    JS->>JS: dragIndex = 2
    JS->>DOM: add .dragging to item[2]

    User->>DOM: drag over item[0]
    DOM->>JS: dragover event (preventDefault)
    JS->>JS: dropIndex = 0
    JS->>DOM: show drop indicator on item[0]

    User->>DOM: release (drop)
    DOM->>JS: drop event
    JS->>JS: reorderTask(2, 0)
    JS->>JS: persist()
    JS->>DOM: render() — rebuild list, attach handlers
```

### Happy path — touch drag, different position

```mermaid
sequenceDiagram
    actor User
    participant DOM
    participant JS

    User->>DOM: touchstart on item[1]
    DOM->>JS: touchstart (record touchStartY, dragIndex=1)
    Note over JS: state = pending-touch

    User->>DOM: finger moves >10px
    DOM->>JS: touchmove (preventDefault — stop scroll)
    JS->>DOM: create ghost element, position at finger
    JS->>DOM: add .dragging to item[1]
    Note over JS: state = dragging

    User->>DOM: finger moves over item[3]
    DOM->>JS: touchmove
    JS->>JS: elementFromPoint → dropIndex = 3
    JS->>DOM: show drop indicator on item[3]

    User->>DOM: lift finger
    DOM->>JS: touchend
    JS->>DOM: remove ghost element
    JS->>JS: reorderTask(1, 3)
    JS->>JS: persist()
    JS->>DOM: render()
    Note over JS: state = idle
```

### Same-position drop (no-op)

```mermaid
sequenceDiagram
    actor User
    participant DOM
    participant JS

    User->>DOM: dragstart on item[1]
    DOM->>JS: dragstart — dragIndex = 1
    User->>DOM: drag briefly, drop back on item[1]
    DOM->>JS: drop — dropIndex = 1
    JS->>JS: fromIndex === toIndex → no-op
    JS->>DOM: remove .dragging class, remove indicators
    Note over JS: state = idle, list unchanged
```

### Cancel / interrupt paths

```mermaid
sequenceDiagram
    actor User
    participant DOM
    participant JS

    Note over User,JS: Mouse: Escape key or drag leaves window
    User->>DOM: press Escape / drag outside viewport
    DOM->>JS: dragend (no preceding drop)
    JS->>DOM: remove .dragging class, remove all indicators
    Note over JS: state = idle, list unchanged

    Note over User,JS: Touch: phone call or system interrupt
    DOM->>JS: touchcancel
    JS->>DOM: remove ghost element
    JS->>DOM: remove .dragging class, remove all indicators
    Note over JS: state = idle, list unchanged
```

---

## Edge Cases

| ID | Scenario | How it arises | Required behaviour |
|---|---|---|---|
| EC-001 | Drop on same position | User drags and drops back to original slot | No-op: do not mutate state, do not call `persist()` |
| EC-002 | Drag cancelled mid-way (Escape / window blur) | User presses Escape or drags outside window | `dragend` fires; restore visuals, no state mutation |
| EC-003 | `touchcancel` (OS interrupt) | Incoming call, system gesture | Remove ghost, restore visuals, no state mutation |
| EC-004 | Touch on ✕ delete button | User taps delete on a draggable item | Skip drag setup; let click/tap event fire normally |
| EC-005 | Single-item list | Only one task remains | Drag never starts (`dragstart`/`touchstart` guard: list length < 2) |
| EC-006 | Empty list | All tasks deleted | No drag targets exist; guard handles it |
| EC-007 | Finger starts over gap between items | `elementFromPoint` returns list container, not an item | Treat as no valid target; if touchend, cancel drag |
| EC-008 | `render()` called while drag in progress | Should not happen — `render()` is only called after drop or delete, never mid-drag | Invariant: never call `render()` during `dragging` state |
| EC-009 | `localStorage` write fails during `persist()` | Storage quota exceeded (rare) | Catch the exception; show inline error "Could not save order"; state in memory is still correct |

---

## Data Requirements

Cross-reference [docs/schema.md](../schema.md).

| Field | Storage | Type | Purpose |
|---|---|---|---|
| `todos_v1` | localStorage | `string[]` | Ordered task list; index = display position |
| `dragIndex` | JS variable (transient) | `number` | Index of the item being dragged |
| `dropIndex` | JS variable (transient) | `number` | Index of the current drop target |
| `touchStartY` | JS variable (transient) | `number` | Y position at touchstart, used to detect threshold |

Transient variables exist only during an active drag and are reset to `null`/`-1` when state returns to `idle`.

---

## API Surface

Cross-reference [docs/api-contracts.md](../api-contracts.md).

| Function | Trigger | Description |
|---|---|---|
| `reorderTask(fromIndex, toIndex)` | drop / touchend | Mutates `state.todos` array |
| `persist()` | after reorderTask | Writes `state.todos` to localStorage |
| `render()` | after persist | Rebuilds DOM, re-attaches all event listeners |

---

## Implementation Notes for the Agent

- Re-attach drag/touch listeners inside `render()` — after each render the old DOM nodes are gone.
- Use `data-index` attributes on `<li>` elements so event handlers can read the current index from the DOM.
- Always call `event.preventDefault()` in `dragover` to enable dropping (browser default cancels drops).
- Always call `event.preventDefault()` in `touchmove` during `dragging` state to suppress scroll.

**Drop indicator (insertion line):**
- Render a thin horizontal `<div class="drop-indicator">` between list items, not a highlight on the target item.
- On `dragover`/`touchmove`, insert the indicator before or after the target item depending on whether the pointer is in the top or bottom half of the item (`clientY < itemRect.top + itemRect.height / 2`).
- Remove all `.drop-indicator` elements before inserting a new one and on cleanup.

**Dragged item visibility:**
- For **mouse**: apply `opacity: 0.4` to the original item while dragging (`.dragging` CSS class). The browser-native ghost image is unaffected.
- For **touch**: apply `opacity: 0.4` to the original item AND create a ghost clone appended to `<body>` with `position: fixed`, following the finger. The ghost is removed on `touchend`/`touchcancel`.
- `elementFromPoint` during touchmove temporarily sets the ghost to `visibility: hidden` before calling it, then restores it — otherwise the ghost is always the topmost element.

---

## Open Questions

All questions resolved.

| # | Question | Decision |
|---|---|---|
| 1 | Should there be a visible insertion-line indicator between items, or a highlight on the target item itself? | **Insertion line** — render a horizontal line between items at the drop position |
| 2 | Should the dragged item remain visible (dimmed) in its original position, or become invisible while a ghost takes its place? | **Remain visible (dimmed)** — apply reduced opacity to the original item for both mouse and touch; touch also shows a ghost at the finger position |
