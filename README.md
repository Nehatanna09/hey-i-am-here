# Hey I am Here

A gentle daily self-growth app. Your little jelly friend greets you each day and
asks how you feel. Five small acts of care grow a plant on your windowsill:

- **Today:** mood check-in with emojis, "Talk it out" with a kind reply, and your plant and streak
- **Affirm:** three new affirmations a day, your own affirmations, and a kind note to yourself
- **Dream:** dream pictures (add your own photos), a vision board, a tiny step for today and WOOP plans
- **Journal:** a new question each day, with your entries kept on your phone
- **Puzzles:** word unscramble, mini sudoku and slide tiles

## Use it on the web

Open **https://nehatanna09.github.io/hey-i-am-here/** on any phone or computer.

## Install it on your phone

1. On your Android phone, open this repository's **Releases** page and tap **Hey I am Here (latest)**.
2. Download **HeyIamHere.apk** and open it.
3. If Android asks, allow your browser to install apps from this source, then tap **Install**.

Every change to `main` makes GitHub build a new APK (see the **Actions** tab).
Installing a newer APK updates the app and keeps everything you saved.

In the Android app, "Talk it out" replies come from kind messages built into the
app. Replies written fresh by Claude are available when the app is opened in Claude.

## How it is built

- `www/` holds the whole app: `index.html` and the mascot picture.
- [Capacitor](https://capacitorjs.com/) wraps it as an Android app (`android/`).
- `assets/` holds the icon and splash images; `npm run icons` regenerates them.
- `.github/workflows/android.yml` builds the APK and publishes it as a release.

## Signing and safety

The app asks Android for one permission only: internet access. It cannot read
contacts, photos, files, messages, location, camera or microphone.

Releases are signed with a private key that is kept in this repository's GitHub
secrets (`SIGNING_KEY_BASE64` and `SIGNING_PASSWORD`), never in the code, so
nobody else can make an update that installs over your copy. Keep your own
backup of that key: without it, a new build cannot update the installed app.
