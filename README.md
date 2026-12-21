# Reyikingtv App Config

Remote configuration file for the Reyikingtv app. The app fetches this file on every launch and resume to check for updates, maintenance, and trailer mode.

**This repo must be public** so the app can fetch it without authentication.

## File

`reyikingtv_app_config.json` — fetched by the app from:
```
https://raw.githubusercontent.com/Jassim-hub/reyikingtv-config/main/reyikingtv_app_config.json
```

## Trailer Mode

Trailer mode keeps the app open but hides all playback, downloads, and episode lists. Only trailers and movie/series cards remain visible.

To **enable** trailer mode:
```json
"trailer_mode": {
  "enabled": true,
  "app_version": "",
  "message": "Full streaming is temporarily unavailable. Browse trailers and content while we work on improvements."
}
```

To **disable** (restore normal operation):
```json
"trailer_mode": {
  "enabled": false,
  "app_version": "",
  "message": "..."
}
```

`"app_version"` — leave empty to affect all versions, or set to a specific version string (e.g. `"1.0.3"`) to restrict only that build.

The app re-checks this file every time it resumes from background, so changes take effect within ~60 seconds.

## Maintenance Mode (Full Block)

Maintenance mode shows a full blocking screen and prevents any app usage.

```json
"maintenance_mode": {
  "enabled": true,
  "app_version": "",
  "message": "Reyikingtv is currently undergoing maintenance. Please check back soon!",
  "scheduled_end_time": "2026-12-22T10:00:00"
}
```

`"scheduled_end_time"` — optional ISO-8601 timestamp shown to users. Leave empty to omit.

## Force Update

```json
"force_update": true,
"latest_version": "1.1.0",
"latest_build_number": 10
```
