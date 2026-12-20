# Missile Forge

A launch-and-upgrade missile game for Android, built as a WebView app around a single HTML game (`app/src/main/assets/index.html`).

Every push to `main` builds a signed APK on GitHub Actions and puts it on the **latest** release as `MissileForge.apk`. Open the Releases page on your phone, download the APK and tap it to install (allow your browser to install apps the first time).

The signing key (`missileforge.keystore`) stays in this repository so each new build installs over the last one and keeps your progress. Keep the repository private.
