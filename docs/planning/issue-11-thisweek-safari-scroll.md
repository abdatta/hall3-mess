# Plan: Fix "This week" menu not scrolling in Safari

GitHub issue: [#11 — This week menu doesn't scroll down in Safari browser](https://github.com/abdatta/hall3-mess/issues/11)

## Problem

On Safari (desktop and/or iOS), the "Menu This Week" tab content does not scroll
down to reveal all dishes when the list is taller than the viewport. The issue
has no further description in the original report, so this plan includes a
short reproduction/diagnosis step before the fix.

## Current behavior (code references)

- Component: `src/app/modules/home/thisweek/thisweek.component.html` /
  `.css` / `.ts`.
- The scrollable region is the `<mat-tab-group>` body. Each tab's content div
  currently sets:
  ```html
  <div (swipeleft)="nextday()"
       (swiperight)="prevday()"
       [style.minHeight]="'95%'"
       [style.touch-action]="'pan-y'"
       [style.user-select]="'text'">
  ```
  (`thisweek.component.html`)
- The associated CSS overrides Angular Material's internal tab body wrapper
  height:
  ```css
  :host >>> .mat-tab-body-wrapper {
      height: 100%;
  }
  ```
  (`thisweek.component.css`)
- There is **no** `-webkit-overflow-scrolling: touch;` anywhere in the
  frontend (confirmed via search across `src/app/**/*.css`), which is the
  classic fix for "momentum scrolling" not engaging inside a nested
  `overflow: auto/scroll` container on iOS Safari.
- A different, unrelated scroll bug was already fixed pre-issue in commit
  `6e0eace` ("Fix touch scroll in this-week menu", Nov 2018) — issue #11 was
  filed afterwards (Jan 2019), so this is a regression or an uncovered edge
  case, not a duplicate.
- `angular.json` / `package.json` show this is Angular 7 with
  `@angular/material` (Material Design "legacy" tabs), so the fix should stay
  within CSS/host-binding overrides rather than assuming a newer Material API.

## Hypothesis

`height: 100%` forcing the tab body wrapper to a fixed height, combined with
`min-height: 95%` on the inner content and no explicit `overflow-y` +
`-webkit-overflow-scrolling` on the scrolling ancestor, is a known Safari
pattern for content that appears to "not scroll" even though it overflows —
the browser doesn't treat the container as a scrollable region with momentum,
and/or the fixed-height wrapper clips content instead of allowing it to grow
and be scrolled by the outer page.

## Proposed solution

1. Reproduce first: load the app in Safari (macOS Safari via BrowserStack/
   real device, or iOS Simulator Safari) with a menu long enough to overflow
   the viewport, and confirm the exact clipping/scroll-lock behavior before
   changing anything.
2. Identify which element is the actual scroll container in the DOM (likely
   `.mat-tab-body-wrapper` or `.mat-tab-body-content` from Angular Material).
   Add to `thisweek.component.css`:
   ```css
   :host >>> .mat-tab-body-content {
       -webkit-overflow-scrolling: touch;
       overflow-y: auto;
   }
   ```
   (exact selector to be confirmed against the rendered DOM/Material version
   in use — Angular Material 7's tab body class names should be verified,
   not assumed).
3. Reconsider the `height: 100%` override on `.mat-tab-body-wrapper` — if it
   is clipping content instead of sizing it to fit, change to `min-height:
   100%` or remove the override and let content define height, re-testing
   the swipe-gesture behavior (`swipeleft`/`swiperight`) still works
   afterward, since those depend on the container filling the tab area.
4. Re-test the fix against: Safari desktop, iOS Safari (real device if
   possible), and confirm no regression in Chrome/Firefox (existing swipe
   gestures, tab switching, spinner display while `menu[day]` loads).

## Files to touch

- `src/app/modules/home/thisweek/thisweek.component.css`
- `src/app/modules/home/thisweek/thisweek.component.html` (only if the
  `min-height`/`touch-action` inline styles need adjusting)

## Acceptance criteria

- On Safari (macOS and iOS), a menu day with more dishes than fit in the
  viewport can be scrolled fully, revealing all dishes in all three meal
  slots (Breakfast/Lunch/Dinner).
- Swipe left/right to switch days still works on touch devices.
- No visual regression on Chrome/Firefox/Edge for the same view.
- No regression to `thisweek.component.spec.ts` (update/extend the spec if
  DOM structure changes).

## Testing notes

- This is a CSS/rendering bug — manual cross-browser testing (or a
  BrowserStack session) is required in addition to any unit tests, since
  Angular's TestBed with jsdom will not reproduce Safari-specific scroll
  behavior.
- No backend changes required.
