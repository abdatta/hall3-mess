# Plan: Update email footer for current Web Incharge(s)

GitHub issue: [#15 — Update email footer for web incharge](https://github.com/abdatta/hall3-mess/issues/15)

## Problem

Every email the app sends (verification, password reset, inactivity
warnings, account deletion notices, etc.) appends a shared footer that
hardcodes contact details for the Web Incharges. Those names/contacts are
stale (2019/2020-era), so residents replying to old-incharge emails may not
reach anyone still active.

## Current behavior (code references)

- `server/src/config/mailer.config.ts`, `Mailer.FOOTER` (private static
  field, ~line 128):
  ```ts
  private static FOOTER = `------` +
    `<div style="font: 10px/1.4 Arial,Helvetica,sans-serif;">` +
      `<p>In case of any difficulty or concern, please feel free to contact any one of us.</p>` +
      `<p>` +
        `Utkarsh Srivastava<br>` +
        `Web-Incharge<br>` +
        `Hall 3 IIT Kanpur<br>` +
        `<a href="mailto:utkarshs20@iitk.ac.in">utkarshs20@iitk.ac.in</a> | 6387196722` +
      `</p>` +
      `<p>` +
        `Swayam Gupta<br>` +
        `Web-Incharge<br>` +
        `Hall 3 IIT Kanpur<br>` +
        `<a href="mailto:swayamg20@iitk.ac.in">swayamg20@iitk.ac.in</a> | 8957370095` +
      `</p>` +
      ... (continues; full footer markup is a string literal built with
      template-literal concatenation)
  ```
- This is appended to every outgoing email in `sendMail()`:
  ```ts
  mailOptions.html += Mailer.FOOTER;
  ```
  so a single edit here fixes the footer everywhere.
- For comparison, `ContactusComponent`
  (`src/app/components/login/contactus/contactus.component.html`) is a
  *separate*, frontend-only contact list (Mess Secretary + Web Incharges)
  that also has hardcoded names/photos and may be similarly stale — worth
  flagging to the maintainer, but is a distinct component from the mail
  footer and not this issue's literal scope (it's also touched by an
  unmerged branch `feature/update-contact-details`, commit `1048af9`,
  "Update contacts and move images to imgur" — check whether that branch
  should be rebased/merged as part of, or instead of, this work).

## Proposed solution

1. Get the current, authoritative list of Web Incharge name(s), email(s),
   and phone number(s) from the repo maintainer / Hall 3 records (this
   cannot be inferred from the codebase — see Open Question below).
2. Replace the hardcoded name/email/phone values inside `Mailer.FOOTER` in
   `server/src/config/mailer.config.ts` with the current incharge(s),
   keeping the existing HTML structure (one `<p>` block per person) so the
   diff is minimal and low-risk.
3. If the number of incharges has changed (e.g. now only one, or three),
   adjust the number of `<p>` blocks accordingly rather than leaving stale
   entries or empty blocks.
4. Consider (optional, out-of-scope unless maintainer wants it bundled):
   externalizing the footer contact list to an env var or small JSON/config
   object so future incharge handoffs don't require a code change +
   redeploy. This is a "nice to have" refactor, not required to close the
   issue — flag it as a suggestion rather than doing it silently, since it
   changes the shape of the fix.

## Files to touch

- `server/src/config/mailer.config.ts` (required)
- Optionally `src/app/components/login/contactus/contactus.component.html`
  if the maintainer wants the frontend contact card list refreshed in the
  same pass (confirm scope first — see Open Question).

## Acceptance criteria

- All transactional emails (verification, reset password, inactivity
  warning, account deletion) show the current Web Incharge(s)' correct
  name, email, and phone number in the footer.
- No leftover references to the outdated names (Utkarsh Srivastava, Swayam
  Gupta) unless one of them is still genuinely the incharge.
- Footer HTML still renders correctly (no broken tags) — verify by setting
  `MAIL_ENABLED` off and checking the logged mail payload, or by sending a
  test email through `server/nodemon.json`'s dev config.

## Testing notes

- Since `sendMail()` short-circuits and only logs the payload when
  `process.env.MAIL_ENABLED` is unset, this can be verified locally without
  actually sending mail: run the server locally, trigger a signup or
  password reset, and inspect the logged `mailOptions.html` for the updated
  footer.

## Open question (blocks implementation)

- **Who are the current Web Incharge(s)?** This is factual, real-world
  information (name/email/phone) that isn't present anywhere in the
  repository and must come from the maintainer before this can be
  implemented. Recommend the maintainer either comments the correct details
  on the GitHub issue, or an implementing agent is given this information
  directly as part of the task brief.
