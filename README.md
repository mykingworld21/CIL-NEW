# CIL -Analytics: live files

This repository feeds an independent Android app and web page. It is not an official Coal India Limited project.

| File | What it is |
|---|---|
| `manifest.json` | Signed list of the current files. The app ignores anything without a valid signature, and anything older than the copy it already has. |
| `data/` | The briefing, encrypted. It cannot be read without the passphrase. |
| `index.html` | The web page. It checks the signature and unlocks the briefing inside the browser. |
| `layout/` | The app's screens, as one HTML file. Contains no briefing content. |

These files are written by a publishing script. Editing them by hand makes the app reject them and keep its last good copy.
