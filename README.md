# SCRAM – real-life hide & seek

Live GPS hide and seek for phones. Host a game, share the 6-character code, runners hide, hunters seek, the zone shrinks.
Static site (GitHub Pages) + a free Firebase Realtime Database for multiplayer.

## 1. Create the database (2 minutes, free)
1. Go to https://console.firebase.google.com and click **Add project** (any name, skip Analytics).
2. **Build → Realtime Database → Create database** (pick a region, start in **test mode**).
3. Open the **Rules** tab, paste the contents of `database.rules.json`, and **Publish**.
4. Copy the database URL shown at the top of the **Data** tab. It looks like
   `https://your-project-default-rtdb.firebaseio.com`

## 2. Put the URL in the game
Open `index.html` and set:

    const FIREBASE_DB_URL="https://your-project-default-rtdb.firebaseio.com";

(You can also test without editing by opening `https://YOU.github.io/REPO/?db=https://your-project-default-rtdb.firebaseio.com`.)

## 3. Put it on GitHub Pages
1. Create a new GitHub repo and upload `index.html`, `README.md`, `database.rules.json`.
2. **Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.**
3. After about a minute your game is live at `https://YOUR-USER.github.io/YOUR-REPO/`.

Send that link to your friends. GitHub Pages uses HTTPS, which phones need for GPS.

## Playing
- Everyone opens the link, allows location, keeps the screen on.
- One person taps **Host a game**, shares the code, picks hunters in the lobby, taps **Start game**.
- Runners tap **I got tagged** when a hunter tags them in person (honour system).

## Notes
- The test-mode rules let anyone with the URL read and write the database. That's fine for a party game, but don't store anything private, and consider tightening rules later.
- No GPS (indoors / desktop)? Use the arrow buttons in the lobby to simulate movement.
- Data is stored under `/d` in your database. Delete it any time from the Firebase console.
