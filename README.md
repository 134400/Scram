# SCRAM – real-life hide & seek

Live GPS hide and seek for phones.

## Multiplayer
`index.html` is set to use your Firebase Realtime Database:

    const FIREBASE_DB_URL="https://scram-d0287-default-rtdb.europe-west1.firebasedatabase.app";

- Make sure the **Rules** tab in Firebase says (then **Publish**): see `database.rules.json`.
- Your database is in the Europe region, so its address ends in `firebasedatabase.app` (already set above).
- Leave the URL empty ("") to use phone-to-phone mode instead (no database needed).

## Put it on GitHub Pages
1. Create a new **public** repo, upload `index.html` and `README.md`.
2. **Settings → Pages → Deploy from a branch → main → / (root) → Save.**
3. Your game will be at `https://YOUR-USER.github.io/YOUR-REPO/`.

## Playing
Everyone opens the link, allows location and keeps the screen on. One person taps **Host a game** and shares the 6-letter code. Others tap **Join with a code**. Runners tap **I got tagged** when tagged in person.
