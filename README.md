# Meeting Notes for Mac

Downloads and updates for **Meeting Notes**, a private meeting recorder that
transcribes and summarizes calls with models running on your own Mac. It has no
account and no cloud service, and your recordings never leave your computer.

## Install

1. Download the `.dmg` file from the **[newest release](../../releases/latest)**.
2. Open it and drag **Meeting Notes** into **Applications**.
3. Open it once. macOS says Apple couldn't verify it: click **Done** (not Move
   to Trash), then go to **System Settings → Privacy & Security**, scroll to
   Security and click **Open Anyway**, and confirm with your password. The app
   isn't notarized by Apple, so this is needed once; updates never ask again.

Needs an Apple silicon Mac (M1 or later) with macOS 12 or newer.

## Updates

You only install once. Meeting Notes checks this page for new versions, and
**Settings → Updates** offers each one: click **Download**, then **Restart**.

This repository holds only the built app. Meeting Notes is built from
[OpenWhispr](https://github.com/OpenWhispr/openwhispr) (MIT license).
