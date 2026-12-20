# Score With Sippy — expanded Android starter with Live Score Sharing

English cricket scoring app. Wagon Wheel intentionally excluded.

## Included
- Quick match creation, teams, players, toss and venue
- Manual ball-by-ball scoring, wickets, wide, no-ball, bye and leg-bye
- Batting/bowling scorecards, fall of wickets, over summary and basic analysis
- Tournament fixtures, manually entered results and points table
- Test series manager and player career summaries
- Local persistence and JSON backup
- **Live score publishing to Firebase Realtime Database**
- **Shareable viewer page (`viewer.html`) that updates live on other phones**
- Android APK build workflow with GitHub Actions

## Build APK from Android phone
1. Upload the contents of this project to a GitHub repository.
2. Open the repository's Actions tab and run `Build Score With Sippy APK`.
3. Download the `score-with-sippy-debug-apk` artifact and extract `app-debug.apk`.

## Enable live score sharing
Live sharing needs a Firebase project and internet access. The Firebase Spark (free) plan may be enough for light testing, subject to Firebase quotas and terms.

1. Create a Firebase project at https://console.firebase.google.com/.
2. Add a **Web App** in Project settings and copy its `apiKey`, `authDomain`, `projectId`, and `databaseURL` values.
3. In Firebase Authentication → Sign-in method, enable **Anonymous** sign-in.
4. Create a **Realtime Database**. In its Rules tab, use the contents of `database.rules.json` from this project and publish the rules. These rules require anonymous authentication; do not change them to unrestricted public write access.
5. Deploy the included `www` folder to Firebase Hosting. From a computer with Firebase CLI this is `firebase deploy --only hosting,database`. (The APK can still be built from a phone using GitHub Actions.)
6. In Score With Sippy → Settings, enter the Firebase Web App values and your Hosting URL (for example `https://YOUR-PROJECT.web.app`), then tap **SAVE & CONNECT**.
7. Open a match → Scoring → **START / UPDATE LIVE SHARE**. Tap **COPY VIEWER LINK** and send the link to viewers.

The viewer link contains the Firebase web API key and a random match identifier. Firebase web API keys are not database passwords; access is governed by Firebase Authentication and Database Rules. Anyone with the shared link can view that match. Do not put private personal information in a public scorecard.

## Important limitations
This is an expanded starter, not a fully validated professional scoring product. Live sharing is implemented but cannot work until Firebase is configured and the viewer page is deployed to Hosting. It requires network connectivity. Match score updates are sent after scoring actions. The tournament fixture results are still manually entered and are not automatically linked to match scorecards. Test follow-on/declaration rules, DLS, detailed dismissal legality, advanced charts, PDF export and full cricket-law edge cases remain incomplete. Test on a real device before relying on it for an official match.
