# Plan: Show "Contact Us" on all non-logged-in screens

GitHub issue: [#13 — 'Facing any issue? Contact us' option in non-logged-in screens](https://github.com/abdatta/hall3-mess/issues/13)

## Problem

The "Contact Us" option is only reachable from the login page. Users stuck on
signup, forgot-password, reset-password, or account-verification screens
(all reachable while unauthenticated) have no way to get help if something
goes wrong on those specific screens.

## Current behavior (code references)

- `ContactusComponent` (`src/app/components/login/contactus/contactus.component.ts`
  + `.html` + `.css`) is a Material dialog listing contact cards (Mess
  Secretary, Web Incharges) with photos, emails, and phone numbers.
- It is opened only from `LoginComponent`:
  ```ts
  // src/app/components/login/login.component.ts
  contactUs() {
    this.dialog.open(ContactusComponent);
  }
  ```
  triggered from `login.component.html`:
  ```html
  Need help?&nbsp;<a (click)="contactUs()">Contact Us</a>
  ```
- The other unauthenticated routes, all guarded by `UnAuthGuard` in
  `src/app/app-routing.module.ts`, have **no** equivalent link:
  - `signup` → `SignupComponent` (`src/app/components/signup/`)
  - `forgotpassword` → `ForgotkeyComponent` (`src/app/components/forgotkey/`)
  - `reset/:rollno/:id` → `ResetPasswordComponent` (`src/app/components/reset-password/`)
  - `verify/:id` → `VerifyComponent` (`src/app/components/verify/`)
  - (`deregister/:id` → `DeleteComponent` is arguably not a "help me" screen,
    but should be considered too for consistency.)
- `ContactusComponent` currently lives under `src/app/components/login/contactus/`
  — a login-specific subfolder — even though the issue asks for it to be
  reusable app-wide.

## Proposed solution

1. **Relocate/promote the shared component** (optional but recommended for
   cleanliness): move `ContactusComponent` out of `login/contactus/` into a
   shared location, e.g. `src/app/components/contactus/` or a `shared`
   module, and export it via `src/app/components/index.ts` so any
   unauthenticated component can import and open it without reaching into
   `login`'s folder. If the existing `@app/components` barrel/module import
   pattern makes this low-risk, prefer that; otherwise keep the component in
   place and simply import it from the other components (smaller diff,
   still satisfies the issue).
2. **Add the same trigger UI** to each of the non-logged-in components'
   templates, matching the existing wording/placement style from
   `login.component.html` (e.g. small "Need help? Contact Us" link, likely
   near the bottom of the form/footer area) for:
   - `signup.component.html`
   - `forgotkey.component.html`
   - `reset-password.component.html`
   - `verify.component.html`
3. **Wire up the click handler** in each corresponding `.ts` file, mirroring
   `LoginComponent`:
   ```ts
   constructor(..., private dialog: MatDialog) {}
   contactUs() {
     this.dialog.open(ContactusComponent);
   }
   ```
   Each of these components will need `MatDialog` injected (check whether
   it's already imported in their modules; `MatDialogModule` must be
   available wherever `ContactusComponent` is declared/entryComponents-ed,
   consistent with Angular 7 Material dialog registration).
4. **Register `ContactusComponent`** as an `entryComponents` (Angular 7
   requires this for dynamically-opened dialogs) in whichever NgModule ends
   up declaring it, and confirm it stays accessible if relocated.
5. Keep content displayed by the dialog itself unchanged — this issue is
   about *placement*, not content (content freshness is tracked separately
   by issue #15 for the email footer, and the dialog also has hardcoded
   names/photos that may be worth flagging to the maintainer, though that's
   out of scope here).

## Files to touch

- `src/app/components/login/contactus/*` (relocate or leave, per decision in
  step 1)
- `src/app/components/signup/signup.component.{html,ts}`
- `src/app/components/forgotkey/forgotkey.component.{html,ts}`
- `src/app/components/reset-password/reset-password.component.{html,ts}`
- `src/app/components/verify/verify.component.{html,ts}`
- `src/app/components/index.ts` (if exporting the relocated component)
- Any NgModule that declares these components, to add `MatDialogModule` /
  `entryComponents` if not already present.

## Acceptance criteria

- A "Contact Us" link/button, visually consistent with the login page's
  version, is present and functional on: login, signup, forgot-password,
  reset-password, and verify screens.
- Clicking it opens the same `ContactusComponent` dialog used today.
- No authenticated (`home`, `mess`, `control`) screens are affected.
- Existing `*.spec.ts` files for touched components still pass; add dialog-
  open assertions where reasonable (spy on `MatDialog.open`).

## Testing notes

- Unit test each updated component to assert `dialog.open` is called with
  `ContactusComponent` on the new trigger's click.
- Manually click through each of the five unauthenticated routes to confirm
  the link renders and opens the dialog correctly, including with route
  params present (e.g. `/verify/:id`, `/reset/:rollno/:id`).
