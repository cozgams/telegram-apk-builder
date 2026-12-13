# telegram-apk-builder

Builds a personal, rebranded **Telegram APK** from the official open-source Android app
([DrKLO/Telegram](https://github.com/DrKLO/Telegram), GPLv3) using GitHub Actions.
The heavy source is cloned on GitHub's servers at build time — this repo only holds the workflow.

## One-time setup: your API keys

1. Log in at <https://my.telegram.org> → **API development tools** → create an app.
2. Copy your **api_id** and **api_hash**.
3. In this repo: **Settings → Secrets and variables → Actions → New repository secret**
   - `TG_API_ID` → your api_id
   - `TG_API_HASH` → your api_hash

Without real keys the APK still builds and installs, but logging in will fail.

## Build the APK

1. **Actions → Build Telegram APK → Run workflow** (optionally set the app name).
2. Wait ~30–60 minutes for the job to finish.
3. Download **telegram-apk** from the run's Artifacts section, unzip, and install the APK
   on your phone (allow "install unknown apps").

## Notes

- The APK is signed with the runner's temporary debug key, so installing a **new build
  requires uninstalling the old one first**. (A fixed release keystore can be added later via secrets.)
- GPLv3: if you distribute the APK to others, you must also publish your modified source.
- Telegram's servers, not the app, control account limits: bulk accounts (100+) are
  likely to be banned regardless of which client they run in.
