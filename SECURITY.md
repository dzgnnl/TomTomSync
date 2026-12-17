# Security

Report vulnerabilities privately: **Security** tab → **Report a vulnerability**.
Please don't open a public issue.

## What TomTomSync accesses

- **The watch over USB**: it reads and deletes activities, writes GPS QuickFix and
  the time zone, and reads, writes and deletes routes. Activities are deleted only
  after the exported copy has been read back; a watch's routes are saved to the routes
  folder before its first route sync.
- **Network**: `gpsquickfix.services.tomtom.com` (sends no personal data),
  `api.github.com` (daily update check), `nom.telemetrydeck.com` (one anonymous usage
  signal a day, see [Privacy](README.md#privacy)) and `www.strava.com` (only if
  connected). The update check and the usage signal can be turned off in Settings.
  No third-party code.
- **Port 8723 on this Mac** (`127.0.0.1` and `::1`): open only during Strava login
  (at most 5 minutes) to receive the OAuth redirect. A random `state` value blocks
  injected logins.
- **Files**, all for your account only (folders 0700):
  - `~/TomTom`: activities in `fit` and `ttbin`, routes in `routes` (with a copy of
    a watch's original route files in `routes/.watch-backup-<serial>`), and the
    lists of uploaded and waiting activities (`strava-uploads.json`,
    `strava-pending.json`).
  - `~/Library/Application Support/TomTomSync`: Strava credentials in `strava.json`
    (0600) and a copy of the watch settings in `settings-<serial>.bin`.
  - Preferences, including a random installation ID for the usage signal.
  - `/tmp/nl.dzgn.TomTomSync.watch.lock`: an empty file, shared by all accounts on
    the Mac, that lets one process at a time use the watch.

## Known limitations

- **Strava credentials** are in a file, not the Keychain, because unsigned builds
  would cause Keychain prompts after every update. Any process running as your user
  can read it. Disconnecting revokes access at Strava.
- **Exported activities and routes** contain GPS tracks, which can reveal your home
  location.
- **Any watch you plug in is synced.** There is no pairing: a device that presents
  itself as a supported TomTom watch gets the automatic sync. Its activities are
  uploaded to your Strava account if connected and, with route sync on, your routes
  are written to it. Don't plug in a watch or USB device you don't trust
  ([#36](https://github.com/dzgnnl/TomTomSync/issues/36)).
- **Other accounts on the same Mac** can stop syncing by holding the lock file, and
  can use the watch over USB themselves.
- **The app can be replaced by any process running as your user**: it is installed
  in a folder you can write to and is not signed with a developer certificate.
- **Releases are not notarized.** They are built by GitHub Actions from the tagged
  source and signed ad hoc. The Homebrew cask removes the quarantine flag, so
  installing from the tap means trusting this repository.
- **Watch data is treated as untrusted.** The parser bounds-checks fields, caps
  processing at 2,000,000 records per file, and is fuzz-tested.
