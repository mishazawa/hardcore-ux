---
name: hardcore-ux
description: Decide and audit how an app behaves: flows, states, input, feedback, errors. Use when designing a screen, flow or interaction, choosing how a feature should work, or auditing an existing UI for friction.
---

# Hardcore UX

Behaviour first, looks last. The job is to remove **friction**: every extra step, wait, decision, lost input, surprise, or moment the user has to think about the app instead of their task. Visual style matters only where it causes friction (contrast, hit targets, layout shift); palettes, fonts and trends are out of scope.

## Steps

1. **Core task.** Write the user's job in one sentence, then the happy path as a numbered list of actions: every click, keystroke, decision and wait. Done when each action is listed and the total is counted.
2. **State map.** For every screen and component on the path, list its states: empty, loading, partial, success, error, offline, stale, huge (10k rows, 200-character names), concurrent edit, no permission. Done when each state has a defined behaviour, or is marked impossible with the reason.
3. **Edge walk.** Walk the path as a hostile user: back, refresh, double-click, close the tab mid-action, slow network, dropped connection, pasted garbage, two tabs open, keyboard only, screen reader. Done when every case has a stated outcome.
4. **Rule pass.** Apply every rule in the Rules section to the path and the state map. Each violation becomes a finding: where, which rule, what it costs the user, the fix. Done when every rule has been checked, not just the ones that came to mind.
5. **Cut.** For each action from step 1, ask: remove it, default it, merge it, or defer it? Done when every surviving action has a reason to exist.
6. **Decision log.** Write the output in the format below.

**Audit branch** (an existing UI given as code, screenshots or a running app): run the same steps from evidence. Read the code for state handling, error paths, loading and focus management. Tag each finding `observed` or `suspected`.

When two designs stay contested after the rule pass, build a throwaway prototype of the flow and try it, instead of arguing.

## Rules

### Speed
- Acknowledge every input within 100 ms (pressed state, optimistic update). Show progress past 1 s. Past 10 s, show an estimate and let the user leave and come back to the result.
- Use optimistic updates for actions that usually succeed; on failure, roll back visibly and say why.
- Keep input live while requests are pending: queue, cancel or supersede the request.
- Preload the obvious next step.
- Keep layout stable: reserve space for async content, so nothing under the cursor moves.

### Forgiveness
- Offer undo instead of confirmation. Confirm only irreversible actions that affect others, and put the consequence in the button label ("Delete 14 files").
- Autosave drafts so they survive refresh, crash, navigation and re-login.
- Place destructive actions apart from frequent ones.

### Control and navigation
- Back restores the exact previous state: scroll, filters, selection, expanded rows.
- Encode view state (filters, tab, selected item) in the URL so it can be refreshed and shared.
- Esc closes the topmost layer. One modal at a time; prefer inline editing and side panels to modals.
- Make every action reachable by keyboard. Frequent actions get shortcuts; apps with more than ~15 actions get a command palette.
- Move focus to where the next action is, and return it to where it came from when a layer closes.
- Make long operations cancellable.

### Input
- Accept any reasonable format (dates, phone numbers, spaces, case) and normalise silently.
- Validate on blur or submit, and keep everything the user typed when showing an error.
- Preselect the most common choice. Ask only for what the app cannot infer or look up.
- Use the right input type: numeric keyboard, `autocomplete` attributes, paste allowed in every field, codes and passwords included.
- Hit targets at least 44 px on touch and 24 px with a pointer, with space between neighbours.

### Feedback and errors
- Every error says what happened, why, and what to do next, placed next to its cause, in the user's language.
- Retry transient failures automatically, and show that it is retrying.
- Show success without interrupting: inline state change or a toast, never a blocking dialog.
- Empty states explain the next action and offer it as a button.

### Consistency and memory load
- Same action, same name, same place, everywhere. Platform conventions beat cleverness.
- Let users recognise instead of recall: recent items, history and current state stay visible.
- Common options visible; rare ones one step away.
- Action labels are verbs ("Export CSV"), not "OK" or "Submit".

### Access
- WCAG AA contrast, usable at 200% zoom, respects reduced-motion settings, labels on icon-only buttons.

## Output format

```
Core task: <one sentence>
Path: <N> actions now → <M> actions after fixes

Findings (worst first)
1. [blocker|major|minor] <where> — <rule> — <cost to the user> — <fix> (observed|suspected)

Decisions
- <choice> — because <rule or reason> — tradeoff: <what it costs>

Open questions
- <what needs the owner's call or a prototype>
```

Severity: **blocker** loses data, dead-ends the user or makes the task impossible; **major** is repeated friction on the core path; **minor** is everything else.
