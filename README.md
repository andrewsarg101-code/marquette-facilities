# Marquette Ward – Facility Request

The booking page for reserving all or part of the meetinghouse, served by GitHub Pages.

- **Live page:** https://andrewsarg101-code.github.io/marquette-facilities/ (later https://booking.mqtward.org/)
- **How it works:** `index.html` is a static page. It sends requests to a Google Apps Script web app
  (the `API_URL` near the top of the script in `index.html`), which checks the Facility Reservations
  Google Calendar, places holds, logs requests to a private Google Sheet, and sends the emails.
  Requests are sent without any Google sign-in, so being signed into several Google accounts doesn't break it.

## Editing

- Change wording or layout in `index.html`, then commit. GitHub Pages updates in a minute or two.
- Keep the `API_URL` line pointing at the Apps Script `/exec` link.
- Room names, admin emails, approval and limits live in the Apps Script project's `CONFIG`, not here.
- The page asks for a ward access code (Apps Script > Project Settings > Script Properties > `ACCESS_CODE`).
  Change or remove it there; no redeploy needed.
- `test/` is a copy of the page wired to a separate test deployment, for trying changes before they go live.

No private data is stored in this repository.
