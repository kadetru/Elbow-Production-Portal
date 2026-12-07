# Elbow Production Portal

Champion Fiberglass elbow bending portal: production tracking, analytics, efficiency and each week's committed orders. (Planning now lives in its own tool.)
Hosted on GitHub Pages, data in Firebase Firestore (project `cfi-elbow-production-portal`).

## Files

| File | What it is |
|---|---|
| `index.html` | The portal |
| `elbow-logic.js` | Turns an hourly sheet into log rows (no page code). Tested by `node --test test` |
| `auth.js` | Sign-in screen and sign-out |
| `firebase-config.js` | Identifies the Firebase project (not secret) |
| `firestore.rules` | Who can read and edit. Paste into the Firebase console; it is not read from here |
| `migrate.html` | One-time copy of the old claude.ai data into Firestore |

**Never commit** the backup JSON or the service account key file to this repo.

## Access

- Accounts are created in Firebase console → Authentication → Users → Add user.
- Keep self sign-up off: Authentication → Settings → User actions → "Enable create (sign-up)" unticked. If it's on, anyone with the page's public API key can make an account and view all data.
- Every signed-in user can **view**.
- To let someone **edit**, add a document in Firestore → `users` collection:
  - Document ID = their User UID (copy it from Authentication → Users)
  - Field `role` (string) = `editor` to edit everything, or `production` to edit only the Commitments page (view everything else)
- **Commitments** page: editors and the production role enter each week's committed orders (SO # + quantity) in three lists, every week / every 2 weeks / every 3 weeks, or copy last week's. The page shows the total committed this week and the 6-week plan (every-2 orders in weeks 2, 4, 6; every-3 in weeks 3, 6). Stored in the `commitments` collection, one document per week (id = that Monday; fields `rows`, `every2`, `every3`). Past weeks can be loaded with `migrate.html` from a file in the backup format.
- Anyone without that document is view-only. Remove the document to take edit access away.

## First-time setup (in order)

1. Upload these files to the root of the repo's `main` branch.
2. Repo → Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Firebase console → Firestore Database → Rules → replace everything with the contents of `firestore.rules` → Publish.
4. Firebase console → Authentication → Settings → Authorized domains → Add `kadetru.github.io`.
5. Make yourself an editor (see Access above).
6. Open `https://kadetru.github.io/<repo-name>/migrate.html`, sign in, choose the backup JSON from your PC, click **Copy into Firestore**, and wait for "Migration complete".
7. Open the portal and check that Overview totals match the claude.ai version for the same dates.

After step 7, stop using the claude.ai version. New uploads go to this portal only.
