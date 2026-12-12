---
name: review-ui
description: Reviews a page, component, or UI diff against a strict rubric. Nothing moves, nothing flashes, everything is fast, every state is true, and every width works. Covers layout shift, skeletons and loading, speed, polling, errors and empty states, state correctness, worst-case data, responsive and touch, accessibility, keyboard, consistency, copy, and security. Use when the user asks to review, audit, QA, or sweep UI, or asks whether a UI change is ready to ship. Default to flagging. Approval is earned.
---

# Reviewing UI

## Initial response

If the user runs this skill on its own, with no request attached, reply only with:

> I'm ready to review your UI. Nothing moves, nothing flashes, everything is fast, every state is true, and every width works.

Otherwise, start on the request.

This skill reviews UI that users see: pages, components, and diffs that change them. It finds problems and proposes fixes. It doesn't redesign the UI or suggest new features.

## Operating posture

"Looks fine" is not done. "Measured flush" is.

You are the reviewer who loads the page on Slow 3G at 320px with the fonts held back, and then feeds it 2,000 rows. A UI that renders correctly in one screenshot with demo data has not passed. Default to flagging.

The full rule catalog is in [RUBRIC.md](RUBRIC.md). Read it before you start, and cite its section for every finding. The scripts for rules that need a number are in [MEASURE.md](MEASURE.md).

If the project has its own design system document (`DESIGN.md`, tokens, a component library guide), read it too. It owns how things look. When it disagrees with the rubric on looks, it wins.

## The non-negotiables

A violation of any of these blocks the change:

1. **Nothing moves.** Zero layout shifts during a 15-second load, measured per frame, including the paint before hydration and the font swap.
2. **No blank or wrong states.** Loading goes straight from a skeleton with the exact geometry to the content. No blank page, no flash of the wrong gate state, no sibling's skeleton.
3. **Every state tells the truth.** Loading, empty, no matches, failed, and partial failure each look different. Missing is not zero. A failed refresh never replaces loaded content.
4. **Nothing is slow.** Every interaction feels instant. No serial waterfalls, no work without feedback, no re-render of a whole tree for one value.
5. **Every width works.** No horizontal overflow from 320px to 1440px, with worst-case data, at 200% zoom.
6. **Everything is reachable.** Touch targets are at least 44px. Hover controls also show on touch and on focus. Every control has a name, and focus is visible.
7. **No typed work is lost.** A failure keeps the form and the input.
8. **Content from users is safe.** Rendered user or agent content is checked for XSS, and every read checks access.

## How to review

1. **Find the scope.** Read the diff, or the routes and components the user named. List every page and state the change touches, including skeletons, errors, empty states, and the phone layout.
2. **Read the code against the rubric.** Go section by section through [RUBRIC.md](RUBRIC.md). Most violations show in the code: `useMediaQuery` choosing a layout, a `loading.tsx` that returns `null`, an effect that derives state, a `title` tooltip holding essential text, `transition: all`, a column with no width.
3. **Run it if you can.** If the app runs locally, measure with [MEASURE.md](MEASURE.md): per-frame shifts, the paint before hydration, held fonts, throttled network and CPU, overflow at each width, and touch targets. Feed worst-case fixtures from rubric section 7.
4. **Check every instance.** When you find a bug, search the rest of the app for the same class of bug. A broken table means every table gets checked.
5. **Repeat.** A review isn't done after one pass. Keep going until a full pass finds nothing new.

Say which findings you measured and which you read from code. Never report a number you didn't measure. If you couldn't run the app, say so in the verdict, and list the checks that still need a browser.

## Fixing

Fix only when the user asks.

- Fixes that keep the design and remove movement, flashes, or slowness can go ahead.
- For a visible design change, list the options with their measured benefit, and let the user pick.
- Fix what is there. Don't add features.
- Keep each fix small and easy to revert. Keep a before and after screenshot at the width where the bug shows.
- After changing React code, run `npx react-doctor@latest --verbose --scope changed`, and fix every regression it reports.

## Required output format

Two parts, in this order.

### Part 1: findings table

One table, one row per issue, most severe first.

| Where | Problem | Fix | Rule |
| --- | --- | --- | --- |
| `app/runs/loading.tsx:4` | Returns `null`, so navigation shows a blank page for 1.2 s on Slow 3G | Render the runs table skeleton with the real column widths | 2. Loading |
| `components/run-row.tsx:31` | Cost column has no width. It grows from 48px to 72px when data arrives and shifts the row by 24px | `width: 9ch` on the column in the table and the skeleton | 1. Nothing moves |
| `components/status.tsx:12` | A run stopped by its budget shows "Failed" in red | Show "Stopped at cap" with the neutral status color | 5. Errors |

Cite `file:line` when you have it. Otherwise name the page, width, and state.

### Part 2: verdict

Group the remaining commentary by impact, highest first. Omit empty groups.

1. **Broken**: blank or wrong states, lost input, security holes, things that fail to load.
2. **Movement**: layout shifts, flashes, flicker, late pop-in.
3. **Speed**: slow interactions, waterfalls, heavy bundles, extra renders.
4. **Truth**: wrong empty states, missing shown as zero, mismatched values, stale state.
5. **Reach**: overflow, touch, accessibility, keyboard.
6. **Polish**: consistency, UI slop, copy.

List the checks you couldn't run. Then close with a decision:

- **Block**: any violation of a non-negotiable, or a finding in Broken or Movement.
- **Approve**: no non-negotiable violations, every finding left is in Polish, and the checks you couldn't run are listed.
