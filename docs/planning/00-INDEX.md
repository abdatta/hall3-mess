# Open Issues — Exploration & Implementation Planning

This folder contains implementation-ready planning documents for the repository's
open GitHub issues, produced by exploring the current codebase (Angular 7 frontend
in `src/`, Node/Express/TypeScript backend in `server/`). Each plan is written so
that a coding agent (human or AI) can pick it up and implement it without needing
to re-derive context from scratch.

## Exploration summary (as of this PR)

| Issue | Title | Status found in codebase | Plan |
|---|---|---|---|
| [#16](https://github.com/abdatta/hall3-mess/issues/16) | Auto remove old inactive user accounts | **Already implemented.** `AccountCtrl.cleanupInactiveUsers` in `server/src/controllers/accounts.controller.ts` (added in commits `376bc70`/`70e69b0`, refined through `85abdfa`, Sep 2022) already does exactly what the issue describes: warns users after `MIN_INACTIVITY_THRESHOLD` (100) days of inactivity, waits `WARNING_INTERVAL` (3) days between reminders, and deletes accounts (plus their tokens) after `MAX_INACTIVITY_THRESHOLD` (110) days, gated by the `SCHEDULE_CLEANUP_INACTIVE_USERS` env var. **Recommend closing this issue** — no plan doc needed. | — |
| [#15](https://github.com/abdatta/hall3-mess/issues/15) | Update email footer for web incharge | **Still valid, needs plan + human input.** The footer (`Mailer.FOOTER` in `server/src/config/mailer.config.ts`) still hardcodes the 2019/2020-era web incharges (Utkarsh Srivastava, Swayam Gupta). Implementation is a one-file text edit, but requires the *current* incharge names/emails/phone numbers, which aren't discoverable from the code. | [issue-15-mailer-footer-refresh.md](./issue-15-mailer-footer-refresh.md) |
| [#14](https://github.com/abdatta/hall3-mess/issues/14) | A new Feedback menu for feedback | **Not implemented.** No feedback-collection UI or API exists. (`NotifyComponent` under `control` is an empty admin push-notification stub, unrelated; `NotwellComponent` is an unrelated "meal delivery when sick" form.) | [issue-14-feedback-menu.md](./issue-14-feedback-menu.md) |
| [#13](https://github.com/abdatta/hall3-mess/issues/13) | 'Facing any issue? Contact us' option in non-logged-in screens | **Partially implemented.** A "Contact Us" dialog (`ContactusComponent`) exists but is wired up only on the login screen (`login.component.html`). Signup, forgot-password, reset-password, and verify screens have no equivalent link. | [issue-13-global-contact-us.md](./issue-13-global-contact-us.md) |
| [#11](https://github.com/abdatta/hall3-mess/issues/11) | This week menu doesn't scroll down in Safari browser | **Likely still present.** No `-webkit-overflow-scrolling` touch-scroll CSS exists anywhere in the frontend, and the "This Week" tab content div (`thisweek.component.html`) has `[style.minHeight]="'95%'"` combined with `mat-tab-body-wrapper` height overrides in `thisweek.component.css`, a known source of clipped/non-scrolling content in Safari/iOS. An earlier, different scroll bug was fixed in commit `6e0eace` (Nov 2018), before this issue was filed (Jan 2019), so this is a distinct, still-open problem. | [issue-11-thisweek-safari-scroll.md](./issue-11-thisweek-safari-scroll.md) |
| [#4](https://github.com/abdatta/hall3-mess/issues/4) | Local store all dishes data in indexeddb on load | **Already implemented.** `DishesService`, `AuthService`, and `TokensService` (`src/app/services/*.ts`) all use `@ngx-pwa/local-storage`'s `LocalStorage` (backed by IndexedDB) to cache dishes/user/token data, added in commit `c49c40d` ("Implement local storage in indexedDB for user, dishes and history"). **Recommend closing this issue** — no plan doc needed. | — |

## How to use these plans

Each plan doc follows the same structure: Problem, Current Behavior (with exact
file paths and line-level context), Proposed Solution, Step-by-Step Implementation
Plan, Acceptance Criteria, and Testing Notes. They intentionally stop short of
writing the actual code diff, so an implementing agent should:

1. Re-read the referenced files to confirm nothing has drifted since this
   exploration.
2. Follow the step-by-step plan, keeping changes scoped to the listed files.
3. Verify against the Acceptance Criteria before opening the implementation PR.
4. Link back to the originating GitHub issue in the implementation PR/commit.

## Suggested next actions for repo maintainer

- Close #16 and #4 as already resolved (or comment linking to the commits above).
- Provide the current Web-Incharge contact details so #15 can be implemented
  (see the "Open Question" in that plan).
- Prioritize #14 (new feature, more effort) and #13/#11 (smaller, well-scoped
  fixes) for an implementing agent.
