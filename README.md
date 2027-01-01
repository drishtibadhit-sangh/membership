# सदस्यता शुल्क पेज — दृष्टिबाधित कार्मिक संघ (राजस्थान)

This repository holds one page: the membership / renewal fee page for the sangh.
It is a plain static page, no build step, no server of ours.

- `index.html` — the page itself (Hindi page text, English form labels).
- `upi-qr.png` — **not yet added.** Upload the sangh's UPI QR image under exactly
  this name and it appears in the QR box automatically. Until then the box shows
  a placeholder.

## Where the entries go

The form posts to a Google Apps Script web app, which appends one row per
submission to this Sheet (owned by the sangh's Google account, not public):

- Sheet: `संघ सदस्यता शुल्क रजिस्टर`, tab `Entries`
- Columns: Timestamp, Member Name, Mobile Number, Post, Department,
  Home District / Place of Posting, Fee Type, Amount, Assistance Amount,
  UPI Reference Number, Payment Date

The Apps Script project holds the same code as `Code.gs` in this repository.
Its settings sit in one block at the top of the script:

- `SHEET_ID` / `SHEET_NAME` — which Sheet and tab receive the rows
- `NOTIFY_EMAIL` — the single address that gets the notification email;
  leave it empty to switch email off
- `EMAIL_MODE` — `per_submission` (one email per entry) or `daily_digest`
  (one email a day). For `daily_digest`, run `installDailyDigestTrigger()` once.

The deployed web app URL appears in `index.html` as the form's `action`.
If the script is ever redeployed as a new deployment, that URL must be updated
in `index.html` too.

## Privacy

The page shows no entries, no list and no counter. Entries exist only in the
Sheet and in the notification emails.
