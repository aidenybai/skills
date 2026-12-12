# UI rubric

The full rule catalog behind the review. It holds the quality bar: nothing moves, nothing flashes, everything is fast, every state is true, and every width works. Every rule here came from a real bug in a shipped UI pull request or review session.

If the project has its own design system document (for example `DESIGN.md`, a token file, or a component library guide), that document owns colors, type, geometry, and components. When a rule here and the design system disagree on how something looks, the design system wins.

"Looks fine" is not done. "Measured flush" is.

## 1. Nothing moves

- Count every layout shift during a 15-second load, and aim for zero. A shift is fixed only when the 15-second window reads 0. Explain any residual exactly, for example "a 1px baseline change on font swap".
- Measure each element's position on every frame, not only with the Layout Instability API. The API reports 0 when React swaps a skeleton for new nodes, and it drops shifts within 500 ms of input. See [MEASURE.md](MEASURE.md).
- Test the paint before hydration. Hold the JavaScript, and stream the HTML in parts with a delay of a few seconds.
- Pick the layout with CSS media and container queries, so the server HTML is right at every width. Never choose a layout with `useMediaQuery` or `matchMedia`. The server snapshot is desktop.
- Nothing that mounts after hydration adds or removes space: portals, effects that read `localStorage`, attributes that a component measures after paint, and defaults that hydrate differently. Reserve that space in the server HTML.
- Give each fixed-layout table column an explicit width that holds its widest value, and use the same widths in the skeleton.
- Size number placeholders to a realistic value, in tabular figures. A total placeholder fits four digits and a comma.
- Animate only `transform`, `opacity`, and `clip-path`. Never animate `left`, `top`, `width`, or `height`.
- Entrance animations and mascots play once. They don't replay on remount, navigation, or a tab switch.
- The fallback font has the same metrics as the web font, so text doesn't reflow when the font loads.
  - Preload the Latin subset, and request a font that a later view uses at first paint.
  - Check the fallback at the real UI sizes, and on Linux Chromium as well as macOS. Linux fallbacks such as DejaVu are much wider. Never add a fallback that makes another platform worse.
  - Where the line count differs between the fallback and the web font, reserve the lines with `min-height: Nlh`.

## 2. Loading and skeletons

- Never show a blank page while loading or navigating. Show a skeleton, or keep the old page up until the new one is ready. A `loading.tsx` that renders nothing is a bug.
- A skeleton has the exact geometry of the content it stands in for, at every width. Measure the final layout first, then build the skeleton from it. Check the phone skeleton on its own, because it often keeps the desktop geometry.
- Build the skeleton from the real component: its styles, its column definitions, and its static copy (headings, labels, hints, buttons). Put variable body text under the bars with `visibility: hidden`, so it wraps the same way.
- Match the element types and units of the real content. A `div` inside a `p` closes the `p`, and rem outlines next to px buttons drift.
- Copy the shape that depends on data: row count, optional columns, and button widths. Store the last shape seen, keyed by owner, state, and filter, and apply it before paint. Use the most common shape as the default for a first visit.
- Never store a layout hint from an error, a filtered result, or another user's data.
- Test each skeleton against short, long, missing, and failed data, not one typical record.
- Loading goes straight from skeleton to content, with no wrong state flashing in between. Decide the gate state (signed in, onboarding done, access granted) before you choose the skeleton. When it is unknown, show a neutral state, not a guess.
- A loading state shows the page that the user will get, never a sibling's. Scope each `loading.tsx` with route groups, and give every parallel route slot its own.
- Alias and unknown URLs lay out as the view they lead to. Redirect in config, keep the query string, and link to the final URL, never to a page that only redirects.
- Hold, don't swap. A part that needs a second query keeps its outline until that query settles. A list shows every item from the start and disables the ones that are still loading.
- Content stays where it is when data arrives. It never jumps to the top.
- Nothing renders twice, flickers, or pops in late. Menu and dropdown text never flickers on open or hover.
- Don't flash a progress UI for work that is usually fast. Show it after about 400 ms, but show a failure at once.
- Images load behind a blur at their final size. A cached image shows at once, and the blur never hides the fallback for a broken image.
- Skeletons and covered content are inert and hidden from assistive technology.
- Don't render a panel or tab before its content exists. Animate it open when the content arrives.
- A skeleton that never resolves is a failure. Test over the URL that people actually use, not only `localhost`.
- Every file and content type renders, or shows a clear fallback (images, binaries, files the viewer can't fetch). Nothing fails to load silently.

## 3. Speed

- Every interaction feels instant. Measure clicks, typing, tab switches, transitions, and scrolling, not only the first load. A slow page or interaction is a bug.
- Profile every interaction, transition, and load with a profiler. Profile storage as well as the network, and push limits until the edge cases break.
- Code views, if the app has them, are at the level of a code editor: cmd-click jumps to a definition or reference at the speed of VS Code. Holding a navigation key (such as `j`) and scrolling stay near 120 fps. Prove it with a recording that shows an FPS counter.
- Try inlining critical CSS to remove stylesheet requests that block rendering.
- Render on the server by default. Add `"use client"` only where a component needs state or browser APIs, so client JavaScript stays small.
- Stream slow parts behind a `Suspense` boundary with a loading shell, so navigation never blocks on them.
- Don't derive state in an effect. Compute it during render.
- Don't render a whole tree again for one changed value. Keep state close to where it is used.
- Look at the network waterfall. Remove serial requests, duplicate requests, and over-fetching. Fire independent requests in parallel, and prefetch from the outline.
- Measure server cold starts and bundle size before you tune the client.
- Cut re-renders, and virtualize long lists. Row height estimates match the real heights, including rem scaling, and focus survives unmounting.
- Share clocks, timers, and media listeners across rows.
- Load heavy dependencies (highlighters, charts, diagrams) only in the views that use them, and highlight code off the main thread.
- No `:has()` rules on `html` or a root pane. They restyle the whole page on every hover.
- Prefetch on intent: hover, not everything up front. Cancel the prefetch on scroll, because content that moves under a still pointer is not intent.
- Watch the idle network for prefetch loops.
- After a decision, prefetch the next item in full, so the next screen opens at once.
- Cache so that going back to a page you already visited is instant. Cache immutable results on the server and on the client.
- Lazy-load anything that the user doesn't see first, and load heavy code with dynamic imports.
- Never make the user wait on a long task with no feedback. Stream it, show progress, or give an ETA. Better, do the work in the background during natural pauses (for example, upload recording parts while the user writes notes), so nothing is left to wait for at the end.
- A slow step in a user flow is a bug, even when the slow part is an AI call.
- If it sometimes fails to load, it's broken.
- Report speed as medians of repeated runs against the base branch, under the same conditions. When timings are noisy, report counts (requests, renders, nodes). Keep a change only if the numbers move.

## 4. Data loading and polling

- Poll only while the data can still change, and only on the views that show it. Stop on the terminal state of the polled resource itself, never its parent's.
- Make polls cheap: ETags and 304s, structural sharing, tail reads that handle a rewind, and trimmed payloads.
- Don't retry a known 404. Bound retries, and cancel requests on navigation.
- Key queries on normalized input, and don't refetch on every keystroke.
- Use a plain `<a>` for links that redirect to sign-in or leave the origin.

## 5. Errors and empty states

- A failed refresh never replaces content that has loaded. Show the error page only when nothing has loaded.
- On a partial failure, show what loaded, and offer Reload for the rest. Wait until every request settles before you decide.
- Error copy names what failed in plain words, and has a button to try again. Never show stack traces, status codes, or decoder messages.
- Errors render inside the app shell, with a way back.
- A status label names the real cause. A job stopped by its budget cap is "stopped at cap", not "failed".
- The empty state tells the truth. Tell apart no data, no matches, still loading, failed, and all skipped.
- Missing is not zero. A value that wasn't reported shows the dash for a missing value. A recorded zero shows 0. Never show a success color or a "+" for a zero, loading, or failed value.
- A signed-in user without access sees an explicit "You don't have access" state, not a generic failure. Sign-in and sign-out never end on "Something went wrong".
- After a round trip to an outside flow (payments, sign-in), resume at the user's real state. Never ask again for a step that is done.
- Finishing an action shows its result, and makes its artifact reachable.
- Forms:
  - Show errors inline, not in the browser's bubble. One message names every missing field, and the label scrolls into view.
  - Clear an error when the field changes.
  - The client enforces the server's limits.
  - Never lose typed work on a failure. Keep the form, and show a toast.

## 6. State correctness

- Hold each flow in one union. A message, choice, or error belongs to the entity it was made for, and it clears when that entity changes.
- One concept has one source of truth. Never split it into two lists or two states.
- Untouched form fields show live server values. Drafts hold only what the user typed.
- Guard each action with one shared predicate, and never offer an action that is known to fail.
- Input survives remounts, the window before hydration, and connection setup.
- The URL, the input, and the applied filter agree after Back, Forward, and navigation to the same path.
- A count that is a link opens exactly the set it counts.
- A value shown in several places matches everywhere. When you fix it in one place, search for all the others.
- Apply decisions optimistically, lock the controls after the save, and roll back with a reason on failure.

## 7. Break the UI with worst-case data

Feed worst-case fixtures that are valid against the schema at the API boundary. Then check every width, 200% zoom, dark mode, RTL, and touch. The page must have no horizontal scroll and no errors.

- Fixtures that broke real UIs: 2,000 runs, a 10 MB log, a $12M cost, `0.30000000000000004`, titles of 140 characters and RTL titles, untitled items, dates in 1969 and last year, HTML and plain-text 500s, 5,000 trace spans, a tree of 12k files, zero rows, 100+ rows, long emails, long country names, 6-digit counts, unbroken URLs, a menu taller than the window, a long code line, and a very short name.
- Format every number: thousands separators, singular and plural, units on durations that roll up past hours, rounded floats, and shares capped at 100%. Show the year on dates outside the current year.
- Truncate the label, never the count or the status. `text-overflow` does nothing on bare text in a flex box, and `min-width: 0` lets a value shrink below its text.
- Never put essential text only in a `title` tooltip, because touch can't hover. Wrap it, or clamp it and give touch another way to read it.
- Glue units to their numbers with non-breaking spaces.
- RTL: use logical insets, isolate bidi runs, and force paths to LTR.
- Cap rendered lists, and virtualize large ones.
- Show an id only when two names clash. Cap categorical colors, and group the rest as "Other".

## 8. Responsive and touch

- Mobile has the same features as desktop, not a reduced version.
- No horizontal overflow, ever. Tables must not be clipped on the left or right. When one table, sidebar, or control is broken, audit every instance in the app.
- Tables fit the content area at 1440px with the sidebar open, and spare width goes to the name column.
- Row layouts respond to their container, not the viewport.
- Side padding on phones is about 16-20px.
- Popups never sit inside `overflow: hidden` parents. Menus cap at the available height and scroll.
- Decorations and negative margins never create sideways scroll.
- Everything is reachable by touch. Controls that show on hover also show on `(hover: none)` and `:focus-visible`. Use pointer events, not `mouseenter`.
- Touch targets are at least 44px, with an invisible hit area that doesn't change the visuals. Check them with `elementFromPoint`, and check that grown areas don't overlap when the layout wraps.
- Don't autofocus inputs on touch, because the keyboard covers the content.
- Respect safe-area insets on fixed controls.
- Tell the user early when a device can't do the task.

## 9. Accessibility

- Small text has at least 4.5:1 contrast, and focus rings at least 3:1. Measure on rendered pixels, in light and dark. Scope a token change to the text that needs it.
- In forced colors, never show state only by fill, text color, or shadow.
- Focus rings are visible: use an outline, not an inset shadow under an image. After a delete, focus moves to the next row. Dialogs return focus to their trigger.
- Screen readers hear each name once. Numbers shown only with an icon have units, every page has an `h1`, and every control has a name.
- Reduced motion covers hover animations and autoplay video too. Under reduced motion, a background video isn't downloaded, and an autoplaying video has a pause control.
- Tab titles are right on every page, including 404s.

## 10. Keyboard and interaction

- Keys that the app holds (push-to-talk, a comment key) never leak into an embedded frame, and the embedded content goes inactive while they are held.
- Keyboard shortcuts work wherever focus is. They skip fields, menus, and dialogs, and keys inside an open menu never trigger page actions.
- Letter shortcuts use `event.key`, with an `event.code` fallback for non-Latin layouts.
- A shortcut that opens a field also focuses it.
- A pending button keeps its label at opacity 0 so its width holds, shows a spinner, sets `aria-busy`, and blocks a second submit.
- Feedback shows on top of everything, so a toast is never hidden behind a modal. Show transient errors from an action as a toast, not as inline text. Form validation errors stay inline (see section 5).
- Don't block input while something else is running.
- Make things directly editable: click a comment to edit it. Editing keeps the comment's look and geometry.
- Summary numbers and names are clickable, and lead to their detail.
- Scroll areas are independent of each other. A custom scroll container restores its own position on Back, and opens new links at the top.
- When older items are prepended, the anchor stays in place, in Safari too.
- A menu's highlight aligns exactly with its item.
- Expanding and collapsing is smooth, not abrupt. Switching tabs after "Show more" never leaves the new tab broken.
- No stray scrollbars on panels that shouldn't scroll.

## 11. Consistency

- One design system everywhere: the same buttons, tables, file trees, spacing, and indentation. Landing, legal, and marketing pages use it too.
- Use the system's existing components (dropdowns, toasts, modals, avatars) instead of building one-offs. Put each shared rule in one component.
- Build a component with several parts as a compound component. The root holds the shared state in a context, and named parts read it, as in `Tabs`, `TabsList`, `TabsTrigger`, and `TabsContent`. Don't add a boolean or render prop for each variation. Let callers compose the parts instead.
- When you port a feature from one app to another, port the component and its styles, and keep the original open beside your build. It isn't done until it matches piece by piece: file tree, indentation, buttons, and spacing.
- Use one code theme and background in every code view.
- Compare new screens side by side with existing ones. They should look identical, not "similar". Match by measured position, not by eye. Page titles sit at the same height on every page.
- Sibling views share their frame, toolbar, and placement. A pane keeps its box when one view falls back to another.
- System and tool messages never look like user messages. Show where each message came from.
- One status has one color and one icon everywhere. If one status has an icon, every status has one.
- Bring the weakest page up to the level of the best one. When a design improves one area, carry it to the rest.
- Follow an established layout before you invent a custom one. Look at real product references, for example on Mobbin, and keep the house style.
- Don't edit the shared component library during a UI sweep. Fix a problem in a shared component with the app's CSS, and flag any deviation from the design system for the design owner to decide.

## 12. Less is more

- Cut UI slop: helper subtitles, explanatory sentences, and descriptions that restate the title. Drawers and side panels count too.
- Keep briefs and onboarding text in the app short. A long brief confuses.
- A small summary table beats a sentence full of numbers.
- Remove any tab, button, section, or feature that duplicates another one or no longer earns its place. Don't build admin UI for settings that can live in code.
- Show each app only the tabs that belong to it. Keep stats that don't help the current task (points, earnings, streaks) off the work screen.
- Remove icons that add nothing, and use icons where they replace text well (for example a GitHub or X icon).
- No decorative clutter: "Step n" labels, ornamental lines, decorative arrows on external links, or card soup.
- Show the minimum: a person is a name and a round avatar with an initials fallback, not a whole profile.
- Hide onboarding controls once the user has used them, but let anyone replay the tutorial.
- Show real data. Never ship placeholder content or empty admin columns.
- No stray characters from falsy renders (a lone `0` from `count && <List />`), and no lists of repeated labels or timestamps.

## 13. Copy

- Copy is short, and generic enough to stay true later ("runs could not load", not "games could not load").
- Use the user's noun. Name things by what users get ("Earnings", not "Payouts"). Keep sentence case.
- Never show internal names, model names, run configuration, or internal facts in UI that users see. The top-left slot holds the product logo.
- Public copy is calm and credible. It is never salesy, and it doesn't read as AI-generated.
- No em dashes, and no spaced hyphen used as a dash.

## 14. Security

- Whenever a page renders content from users or agents, check it for XSS and remote code execution.
- Check the viewer's access on every read, not only on writes.
- Every input that users control, and every feature that costs money (chat, uploads, dictation), has rate limits and spam limits from the start.
- Show unfinished features to admins first.

## 15. Process

### Find and verify

- Reproduce the problem first: record a video, and inspect it frame by frame. Then fix it. Test media paths (microphone, recording, upload) on purpose.
- Keep a before and after screenshot for every fix, at the width where the bug shows.
- Go through every page, every state, and every edge case, and fuzz navigation, including client transitions between pages.
- A sweep isn't done after one pass. Keep looking until a full pass over every page finds nothing new. Hunt for edge cases yourself. Don't wait for reports.
- When you find one bug, check every page for the same class of bug.
- Play-test with real data as well as worst-case fixtures.
- Test this matrix:
  - widths 1440, 1024, 768, 390, 375, 360, and 320px, plus sweeps near each breakpoint
  - touch emulation, both orientations, and the on-screen keyboard
  - Fast 3G and Slow 3G, with a 4x CPU throttle
  - fonts held back by 4 seconds
  - light, dark, and forced colors
  - 200% and 400% text
  - English and one CJK language, such as Korean
  - Chromium, WebKit, and Firefox, on macOS and on Linux, and on real phones and tablets
  - personas: a new user, a returning user, a signed-out visitor, and an admin
- Production is read-only. Tours follow links, never buttons. Test signed-in and onboarding states with local stubs, and never commit the stubs.
- After you change React code, run `npx react-doctor@latest --verbose --scope changed`, and fix every regression before you commit. For a full cleanup pass, run `npx react-doctor@latest --verbose`.
- Before you merge a change to behavior or speed, play-test the real flow end to end. A smoke test isn't enough.
- Check for regressions, and diff pixels before you ship. A change meant to be invisible has zero differing pixels.
- Test the true merge base and the branch with the same data, and interleave the samples.

### Scope of a fix

- Don't change the visible design without asking. Fixes that keep the design and remove movement can go ahead. For a visible change, list the options with their measured benefit, and let the human pick.
- Fix what is there. Don't suggest new features.
- Ship the plain version first, then refine it. Keep each change small and easy to revert.
- Implement every layout decision agreed earlier in the conversation before you call the work done.
- During a UI sweep, stay out of critical code that isn't UI (logging, job plumbing).

### Hand off

- After every UI change, give the human a link to try, without being asked: a local build they can open from a phone, or a preview deploy.
- Record a video of the working feature, host it, and send the link. Record it again after each fix. Show visual output as a gallery or video, not as file paths.
- Demo videos use the real UI with its existing styles and no added cards. Keep them short and at high resolution.
- Put the before and after screenshots and the video in the pull request description.
- The pull request has a table of measured before and after numbers per width and condition, and a "Not in this pull request" list of the known gaps.
- End a sweep with a summary of every fix and a link to try it.
