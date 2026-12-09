# Elbow Production Portal (retired)

Retired in December 2026: production tracking, the production log, efficiency and weekly commitments now live in **NetSuite**.

- **The link** (GitHub Pages) now shows a "This portal has moved to NetSuite" notice. `index.html` is that notice and nothing else.
- **The data** is kept in Firebase project `cfi-elbow-production-portal`, read-only: `firestore.rules` lets signed-in users read it and blocks all changes. Those rules only take effect once pasted into Firebase console → Firestore Database → Rules → Publish.
- **The last full version of the portal** is commit `9759292` in this repo's history. To bring it back: restore that commit's files, and paste its `firestore.rules` into the console again.

**Never commit** the backup JSON or a service account key file to this repo.
