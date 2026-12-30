# 0.1.0-beta.2 — unstable release notes

This release declares the settings-write capability used to persist interrupted
push recovery state.

AD8IS Wavelog pushes new contacts from a Halo operation to Wavelog API v2.
In the operation menu, open **Export Logs → Sync & Push to Services** and select
**Push new QSOs to Wavelog**. Halo API 28 and the Data Transfer experiment
(`EXP PUSH`) are required on builds where that experiment remains gated.

When a station-location is missing, Push opens a review to create and link it.
After creation, Halo displays the instruction to tap Push again as an error.
Multiple missing locations can require additional taps. Complete each review
promptly because Halo gives a push hook one minute. Callsign, six-character
grid, SOTA and POTA references determine the station identity.

The full workflow uses `station:read`, `station:write`, `logbook:read`,
`logbook:write`, `lookup:read` and `qso:write`. Use a public HTTPS Wavelog
server and API v2 token. Private notes and lookup-enriched fields are excluded.
The native path sends a selected subset of ADIF fields listed in README.md.
Wavelog may forward JSON-created QSOs according to station settings.

Edits and deletions are not synchronized. A duplicate already in Wavelog is
reported without linking it to Halo. Dashboard uploads and native uploads have
separate tracking. If a write response is lost, inspect Wavelog, then use
**Review paused push…** in the Wavelog dashboard menu before retrying.

The dashboard remains available for connection tests, previews, diagnostics
and recovery.

The user verified the native workflow on a phone, including missing-station
creation and upload. Automated tests and package checks are recorded in
TESTING.md. Exact device/build details and individual test results are not
recorded. The source is AGPL-3.0-only and includes the MIT SDK notice.
