# Bake Boss (Private)

Single-user, offline, PIN-encrypted accounts app. No server, no sign-up.
Data is encrypted on the device (AES-256-GCM, key derived from your PIN with PBKDF2, 310,000 rounds). Forgotten PIN = data cannot be recovered; use Settings > Encrypted backup regularly.

## Install via GitHub Pages / GitHub Pages மூலம் இன்ஸ்டால் செய்ய
1. github.com > New repository > name: `bake-boss` (Public) > Create.
2. "uploading an existing file" > upload ALL files from this folder (index.html, sw.js, manifest.webmanifest, icons, .nojekyll) > Commit.
3. Settings > Pages > Source: "Deploy from a branch" > Branch: `main` / `(root)` > Save.
4. After ~1 minute open `https://<your-username>.github.io/bake-boss/` on your phone in Chrome.
5. Chrome menu (3 dots) > Add to Home screen / Install app.

Tip: the repository is public but contains only the app, never your data. Your data stays in your phone's browser, encrypted.
(.nojekyll கோப்பு மறைந்திருந்தால் பிரச்சனை இல்லை; பதிவேற்றம் செய்யப்படாவிட்டாலும் வேலை செய்யும்.)

## New in this version / இந்தப் பதிப்பில் புதியவை
- Dashboard: expected monthly sale (average per day × days in month), leave days list, expenses grouped by Main category → Subcategories, and **Export Dashboard (PDF)** at the end of the page.
- Notes: optional reminder date and time (✏ to edit). Notifications need permission; they fire while the app is open/in background, and on browsers that support scheduled notifications even when closed. For a guaranteed alert use "📅 Add to phone calendar" in the note's edit window.
- Accounts: tap any ledger entry to edit or delete it; ✏ next to 🗑 renames the account.
- Categories: Settings > Manage categories now has Main category and Subcategory. Entries pick a subcategory. Existing categories were moved under a main category called "General" - re-add them under new mains to regroup (past entries regroup automatically).
- Updating an installed app: re-upload all files to GitHub, then close and reopen the app (sw.js changed).

## Update 2
- Entry form: choose Main category first, then its Subcategory.
- Settings > Share my data (export) creates an encrypted .bbs file (own share password); Settings > Import shared data adds that person's accounts, entries, notes, recipes, costs and categories to yours without deleting anything.

## Update 3
- Share my data: choose sections (Accounts / Recipes / Other) before creating the .bbs file.
- Import shared data: choose the file + password, tick the sections to import. Everything is added as NEW entries in the same section; existing data is never changed.
