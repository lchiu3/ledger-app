# Road to Rich — Web App Version (no Xcode, no Mac needed after setup)

This is the same Road to Rich app, but as a plain website you add to your iPhone's
home screen — no Xcode, no Developer Mode, no 7-day expiry, no Mac required
once it's online.

## What's new
- Your own uploaded icon (mint circle, dollar sign) is now the app icon at all sizes.
- Tap the "Road to Rich" title at the top of the app to rename it — it's saved on your device.
- Reminders can now repeat **Weekly, Monthly, Bi-monthly (every 2 months), or Yearly** — pick this when adding or editing a reminder.

## What's inside
```
LedgerWeb/
├── index.html      ← the whole app
├── manifest.json   ← tells iOS this can be "installed" like an app
├── sw.js           ← lets it work offline once installed
├── icon-180.png
├── icon-192.png
└── icon-512.png    ← app icon, various sizes
```

## The trade-off, honestly
- ✅ No Xcode, no Mac, no Developer Mode, no weekly reconnect
- ✅ Works offline once added to your home screen
- ❌ Notifications only fire while you actually have Road to Rich open (or very
  recently open) — it can't wake itself up in the background on a timer the
  way the native iOS version could. Open it once a day and it'll check for
  anything overdue right away.
- ⚠️ Needs to live at a real web address (not just a file on your computer)
  for "Add to Home Screen" and saved data to work properly on iPhone.

## Step 1 — Put it online (free, ~5 minutes, using GitHub Pages)

1. Go to **github.com** and sign up for a free account if you don't have one.
2. Click the **+** in the top-right → **New repository**.
3. Name it anything (e.g. `ledger-app`) → make sure **Public** is selected →
   click **Create repository**.
4. On the new repo's page, click **uploading an existing file** (or drag files
   onto the page).
5. Drag in all six files from the `LedgerWeb` folder (`index.html`,
   `manifest.json`, `sw.js`, and the three `icon-*.png` files) → scroll down →
   click **Commit changes**.
6. In the repo, go to **Settings** (top tab) → **Pages** (left sidebar).
7. Under **Source**, choose **Deploy from a branch** → Branch: **main** →
   folder: **/ (root)** → **Save**.
8. Wait about a minute, then refresh that Pages settings screen — it'll show
   a green box with your live URL, something like:
   ```
   https://yourusername.github.io/ledger-app/
   ```

That URL is your app's permanent home. Open it in Safari on your Mac first
just to confirm it loads and looks right.

## Step 2 — Add it to your iPhone home screen

1. On your iPhone, open **Safari** (must be Safari, not Chrome — "Add to
   Home Screen" for apps only works properly in Safari on iOS).
2. Go to the URL from Step 1.
3. Tap the **Share button** (square with an arrow pointing up, in the bottom
   toolbar).
4. Scroll down and tap **Add to Home Screen**.
5. Tap **Add** in the top-right.

You'll now have a **Road to Rich** icon on your home screen that opens full-screen,
like a real app — no browser bars, no address bar.

## Step 3 — Turn on notifications
Open the app from your home screen icon (not from a regular Safari tab —
notifications work best from the installed version), tap the **bell icon**,
and allow notifications when iOS asks.

## Making changes later
Same idea as before: come back to this chat, ask for whatever change you
want, and I'll give you an updated `index.html`. Then:
1. Go to your GitHub repo in a browser
2. Click on `index.html` → click the **pencil (edit)** icon → select all,
   delete, paste in the new content → **Commit changes**
3. On your iPhone, open the installed app and pull down to refresh (or close
   it fully from the app switcher and reopen it) to pick up the update

No Terminal, no Xcode, no Mac required for updates either.
