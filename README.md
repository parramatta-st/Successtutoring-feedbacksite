
# Lesson Feedback – v17 (final)

### Fix in this release
- **Infinite scroll on mobile fixed**:
  - Disabled `backdrop-filter` for the fixed bottom action bar (Safari bug workaround).
  - Added `overscroll-behavior: none` and `min-height: 100dvh` to `html, body`.
  - Adjusted bottom padding spacer so content never sits under the bar and no extra space accumulates.

### Still included
- Multi-campus, campus-specific email sending (`CAMPUS_MAIL_JSON`).
- Login/password per campus (`TUTOR_PASSWORDS_JSON` or `TUTOR_PASSWORD`).
- CSV auto-load for contacts/curriculum/tutors from Google Sheets.
- Pronoun-aware tokens (`{they}/{their}/{is_are}` etc.).
- Undo send, duplicate-guard, autosave drafts, export sent CSV.
- Dark/light themes with consistent text and controls.

See `.env.example` for all env vars.
