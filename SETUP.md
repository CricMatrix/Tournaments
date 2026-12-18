# Cricmatrix — IPL repo: files, structure and setup

Everything here was tested on a simulator (sheets, Apps Script logic, page with a stubbed Google login).
Nothing has run against a real Firebase project, a deployed web app, or your live sheet — step 5 below is the real test.

## 1. What you get

| File | Goes to | New / changed |
|---|---|---|
| `index.html` | GitHub repo | NEW version: Google login, short names, tokens screen, stats, copy-summary, stadium background |
| `bg.jpg` | GitHub repo | NEW (your stadium photo, compressed) |
| `Code.gs` | Apps Script | REPLACES your old Code.gs (login, names, deadline, locking) |
| `Tokens.gs` | Apps Script | NEW (entry fee, prizes, Ledger) |
| `NextMatch.gs` | Apps Script | REPLACES old (picks next FUTURE match, fixes link cells, settles tokens) |
| `FreezeBlocks.gs` | Apps Script | REPLACES old (freezes match info only after the real toss) |
| `ExtraordinaryPoints.gs` | Apps Script | REPLACES old (per-innings scoring, fielder column fix) |
| `GeminiPrediction.gs` | Apps Script | REPLACES old (XI search, varied option, backup entry) |
| `MatchArchive.gs`, `ActualScoreSync.gs` | Apps Script | UNCHANGED — they come with your sheet copy |

## 2. Repository

```
your-ipl-repo/
├─ index.html        ← from this package
├─ bg.jpg            ← from this package
├─ logo.png          ← copy from your old repo
├─ manifest.json     ← copy from old repo; change "name"/"short_name" (e.g. "Cricmatrix IPL")
├─ sw.js             ← copy from old repo; change its cache name/version, and add bg.jpg to its file list if it has one
├─ rules.html        ← copy from old repo; edit the text (entry fee / token prizes)
└─ icons…            ← whatever manifest.json points to
```

1. GitHub → New repository (e.g. `cricmatrix-ipl`), public.
2. Upload the files above. Settings → Pages → Source: *Deploy from a branch* → `main` / root.
3. Your URL: `https://<your-github-name>.github.io/cricmatrix-ipl/`
4. Open `index.html`, fill the **CONFIG block at the top** (after the sheet and Firebase steps):
   ```js
   TITLE:'IPL 2027',
   SHEET_ID:'<long id from the sheet URL>',
   APPS_SCRIPT_URL:'<web app URL ending /exec>',
   LEADERBOARD_GID:<number after #gid= on the Leaderboard tab>,
   BILATERAL_GID:<number after #gid= on the Bilateral tab>,
   FIREBASE:{apiKey:'…',authDomain:'…',projectId:'…',appId:'…'},
   ```

## 3. Firebase (free "Spark" plan — Authentication only)

You do NOT need Firestore, Storage or Functions.

1. https://console.firebase.google.com → **Add project** → name it (e.g. `cricmatrix-ipl`) → Analytics off → Create.
2. **Build → Authentication → Get started → Sign-in method → Google → Enable** → choose a support email → Save.
3. **Authentication → Settings → Authorized domains → Add domain** → `<your-github-name>.github.io` (and your own domain if you use one).
4. **Project settings (gear) → General → Your apps → `</>` Web** → register the app (no hosting) → copy the config values `apiKey`, `authDomain`, `projectId`, `appId` into `CONFIG.FIREBASE` in `index.html`.
5. Keep the same `apiKey` for `CMX_FIREBASE_API_KEY` in `Code.gs` (below). Firebase web keys are not secret.

## 4. Google Sheet

1. Open your current Cricmatrix sheet → **File → Make a copy** → name it "IPL 2027". (Your old sheet stays untouched.)
2. In the copy, clear / delete:
   - `Prediction LO`: clear `A2:V21`, `S24:T43`, `C22`, `D22:G22`
   - delete the tabs `History` and `History Players` (they are re-created automatically on the first archive)
   - `Leaderboard`: clear the data rows, keep the header
3. `Upcoming`: columns I (match ID) and J (start time, e.g. `2027-03-28T19:30:00+05:30`) — replace with the IPL fixtures. Past matches are ignored automatically.
4. **First match by hand** (the archive button sets every later one for you):
   - `Bilateral`: team names `B1` / `E1`, squads (A–C and D–F), `N1` = team cap, `H1` = deadline as TEXT like `2027-03-28T19:30:00+05:30`
   - `Prediction LO!A45` = `Scorecard T20`
   - `D45` on the Scorecard sheets = the first match ID
5. **Share → General access → Anyone with the link → Viewer** (the page reads the sheet read-only).
6. **Extensions → Apps Script** (the copy carries your scripts). Replace/add the six `.gs` files from this package (delete the old `Code.gs` content first). Then in `Code.gs` set:
   - `CMX_FIREBASE_API_KEY` = the Firebase `apiKey`
   - `CMX_BILATERAL_GID` = the gid number of the Bilateral tab in THIS copy (check the URL — copies may differ)
7. **Project Settings → Script properties** → add `GEMINI_API_KEY`.
8. **Deploy → New deployment → Web app** → Execute as: **Me**, Who has access: **Anyone** → Authorize → copy the URL (ends `/exec`) into `CONFIG.APPS_SCRIPT_URL`.
   After any later change to `Code.gs`: Deploy → Manage deployments → ✏️ → Version: New version.
9. **Triggers** (a copy does not bring triggers): run these once from the editor
   `setupFreezeTrigger`, `setupActualScoreSyncTrigger`, `setupExtraordinaryPointsTrigger`, `setupAIAutoTrigger`
   and add by hand: Triggers → Add trigger → `handlePredictionTrigger` → From spreadsheet → On edit.
10. Re-assign the archive button image to `archiveMatch` if the copy lost it (image → ⋮ → Assign script).

Tabs created automatically: `Players` (when the first person picks a name), `Ledger` (first archive), `History`, `History Players` (first archive).

## 5. First test (do this before the season)

1. Open the page → Predict tab → **Continue with Google** → choose a name (2–10 characters) → submit a prediction.
   Check `Prediction LO` row 2 shows that name, and a `Players` tab appeared.
2. Run `testGeminiConnection()` in the editor → Logs should say `OK after …s`.
3. Run `previewNextMatch()` → it should name the next future fixture and show the format.
4. After a real or practice match: press the archive button → `History`, `History Players` and `Ledger` appear; open **💰 Tokens** in the app.
   `tokenAudit()` must show `TOTAL (must be 0)`.

## 6. The rules the code follows

- Entry fee 10 tokens per match played. Pool = players × 10. The top half of players (rounded down, min 1) share it with weights stepping down by one from (winners + 2) to 3: 6 players → 25/20/15; 4 → 23/17; 10 → 28/24/20/16/12. Ties split. No result → nobody pays. The AI entry never pays or wins.
- With 16+ players the lowest winning places pay slightly less than the entry fee (up to 15 players every winner is at or above break-even).
- Names: 2–10 characters, letters/numbers/space/dot/dash/underscore, unique, cannot be changed by the player. Fix typos with `cmxRenamePlayer('Old','New')`.

## 7. Not verified / known limits

- Real Google sign-in on phones (popup vs redirect), the deployed web app, and IMPORTXML for IPL match pages.
- Gids after "Make a copy" (check them — step 4.6 and the CONFIG block).
- If predictions are full (20), people who already submitted cannot re-open the form to edit.
- The Leaderboard (points) tab still reads the Leaderboard sheet; the token table is the new season table.
