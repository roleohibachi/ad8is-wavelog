# AD8IS Wavelog

Push new Halo operation QSOs to a public HTTPS Wavelog API v2 server. Open the
operation’s **Export Logs → Sync & Push to Services** and select **Push new QSOs
to Wavelog**. API 28 is required. On experimental builds, enable Data Transfer
by typing `EXP PUSH` in the callsign field.

Configure your URL and `wl2_` token in Settings → Accounts → Wavelog. The
complete workflow uses `station:read`, `station:write`, `logbook:read`,
`logbook:write`, `lookup:read` and `qso:write`.

Push checks callsign, grid, SOTA and POTA against Wavelog station-locations.
When a location is missing, review and confirm its creation, then tap Push
again. Halo displays the instruction as an error. Multiple missing locations
may require additional taps. Check lookup suggestions against your operating
location before creating a station.

Edits and deletes do not sync. Correct them in Wavelog too. Existing contacts
reported as duplicates are not linked to Halo automatically. If a push outcome
is uncertain, inspect Wavelog, then use **Review paused push…** in the Wavelog
dashboard menu before retrying.

The extension requests settings-write access to persist interrupted-push recovery
state. The extension requests wildcard network access for user-supplied Wavelog
hostnames. It requires a trusted public HTTPS endpoint. Halo may follow server
redirects. Use a trusted canonical URL. See the project README for fields sent,
settings and limitations.
