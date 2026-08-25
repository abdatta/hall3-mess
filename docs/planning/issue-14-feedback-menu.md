# Plan: New "Feedback" menu for residents

GitHub issue: [#14 — A new Feedback menu for feedback](https://github.com/abdatta/hall3-mess/issues/14)

## Problem

Residents have no in-app way to submit general feedback about the mess
(food quality, service, suggestions, etc.). The issue asks for a new
"Feedback" menu item for residents to submit feedback.

## Current behavior (code references)

- `src/app/modules/home/home-routing.module.ts` defines the resident-facing
  nav (`navs` array) and route children: `Book`, `Pre-book`, `Menu This
  Week`, `Bills and History`, `Change Password`, `Credits` (plus commented-
  out `Not Well`/`Guestroom`/`Notifications` entries — this is the pattern
  to follow for adding a new nav item + route + component).
- `NotifyComponent` (`src/app/modules/control/notify/`) is an **empty**
  stub in the *admin* `control` module for push-notification composition —
  unrelated to resident feedback, and not implemented either.
- `NotwellComponent` (`src/app/modules/home/notwell/`) is the closest
  existing example of a simple resident-facing form (radio buttons + text
  fields + submit button in a `mat-card`), useful as a structural template,
  but is about requesting sick-meal delivery, not feedback, and appears to
  be currently disabled (commented out of `home-routing.module.ts`).
- No backend model/controller/route exists for feedback today. Existing
  simple-resource patterns to mirror:
  - `server/src/schemas/dish.schema.ts` + `server/src/models/dish.model.ts`
    for a minimal Mongoose schema/interface pair.
  - `server/src/controllers/dishes.controller.ts` +
    `server/src/routes/dishes.route.ts` for a controller/router pair, wired
    into `server/src/server.ts` (`models()`, `controllers()`, `routes()`
    methods) and mounted under `/api/<resource>`.
  - `src/app/services/dishes.service.ts` for the Angular `HttpClient`
    service pattern (including offline/`Network` handling via
    `@ngx-pwa/offline`, though feedback submission likely does not need
    offline caching of *results*, only graceful failure).

## Proposed solution

### Backend
1. Add `server/src/schemas/feedback.schema.ts`:
   ```ts
   export let FeedbackSchema: Schema = new Schema({
     rollno: { type: String, required: true },
     message: { type: String, required: true },
     category: { type: String, enum: ['Food Quality', 'Service', 'Suggestion', 'Other'], default: 'Other' },
     createdAt: { type: Date, default: Date.now }
   });
   ```
   (fields to be finalized with whoever owns the product decision — see
   Open Questions.)
2. Add `server/src/models/feedback.model.ts` mirroring `dish.model.ts`'s
   `Document`-extending interface.
3. Add `server/src/controllers/feedback.controller.ts` with at minimum:
   - `submitFeedback` (authenticated resident POSTs `{ message, category }`;
     controller fills `rollno` from `req.user`).
   - `getAllFeedback` (permission-gated, e.g. `checkPermissions('view_feedback')`
     following the exact pattern used in `dishes.route.ts` for
     `edit_dishes`) for admins/mess-committee to review submissions in the
     `control` module.
   - Optionally, call `this.mailer.sendNewFeedbackNotification(...)` (new
     method on `Mailer` in `mailer.config.ts`, following the existing
     `sendInactivityWarningMail`-style pattern) to notify the mess secretary
     by email when feedback is submitted — confirm with maintainer whether
     this is wanted before implementing, to avoid unwanted mail volume.
4. Add `server/src/routes/feedback.route.ts` mirroring `dishes.route.ts`,
   mounted in `server/src/server.ts` as
   `this.app.use('/api/feedback', FeedbackRoute.create(this.feedbackCtrl, this.accountCtrl));`
   alongside the other `routes()` registrations, and instantiate
   `this.feedbackCtrl` in `controllers()` next to the other controllers.

### Frontend (resident-facing)
5. Add `src/app/models/feedback.model.ts` (interface matching the schema).
6. Add `src/app/services/feedback.service.ts` with `submitFeedback(...)`
   calling `POST /api/feedback`, following `DishesService`'s
   `HttpClient` + `catchError(this.handleError)` pattern.
7. Add a new component, e.g. `src/app/modules/home/feedback/feedback.component.{ts,html,css}`,
   structured like `NotwellComponent` (a `mat-card` form) but with a
   category dropdown/radio and a multi-line `matInput textarea` for the
   message, a submit button, and a `MatSnackBar` confirmation on success/
   failure (mirroring `LoginComponent`'s snackbar usage).
8. Register the new component + route in
   `src/app/modules/home/home-routing.module.ts`:
   - add `{ title: 'Feedback', url: '/home/feedback', icon: 'feedback' }` to
     `navs`.
   - add `{ path: 'feedback', component: FeedbackComponent }` to the route
     children.
   - import `FeedbackComponent` and declare it in `home.module.ts`.

### Frontend (admin-facing, optional/follow-up)
9. Optionally add a read-only "Feedback" view under `control` module
   (mirroring `control/notify` or `control/edit-dishes` structure) so
   mess-committee members with the right permission can review submissions.
   This can be split into a separate, smaller follow-up PR if scope needs
   to be trimmed.

## Files to add/touch

- `server/src/schemas/feedback.schema.ts` (new)
- `server/src/models/feedback.model.ts` (new)
- `server/src/controllers/feedback.controller.ts` (new)
- `server/src/routes/feedback.route.ts` (new)
- `server/src/server.ts` (wire up model/controller/route)
- `server/src/config/mailer.config.ts` (optional new mail method)
- `src/app/models/feedback.model.ts` (new)
- `src/app/services/feedback.service.ts` (new)
- `src/app/modules/home/feedback/feedback.component.{ts,html,css,spec.ts}` (new)
- `src/app/modules/home/home-routing.module.ts`
- `src/app/modules/home/home.module.ts`
- (optional/follow-up) `src/app/modules/control/**` for an admin review view

## Acceptance criteria

- A logged-in resident sees a "Feedback" entry in the home nav and can
  submit a message (with category) that is persisted server-side and
  associated with their roll number.
- Submission gives clear success/error feedback via snackbar, consistent
  with the rest of the app's UX (see `LoginComponent`).
- Unauthenticated users cannot hit the submit endpoint (reuse
  `AccountCtrl.checkAuth`, mirroring how `dishes.route.ts` or
  `accounts.route.ts` protect resident-only actions).
- New backend files pass `npm run lint` in `server/` (tslint) and existing
  server tests (if any) still pass.
- New frontend files pass the existing Angular build/lint and have basic
  `*.spec.ts` coverage consistent with sibling components.

## Open questions (need maintainer/product input before/while implementing)

- Exact feedback categories/taxonomy (or should it just be free text?).
- Should feedback be anonymous or tied to the resident's roll number (the
  rest of the app is roll-number-centric, so tying it is the path of least
  resistance, but this is a product decision)?
- Should submitting feedback trigger an email notification, and if so, to
  whom (mess secretary vs. web incharge vs. both — see the same contact
  list surfaced in `ContactusComponent`)?
- Is an admin-facing review UI in scope for the first version, or a
  fast-follow?
