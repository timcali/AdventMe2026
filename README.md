# Holiday advent calendar: setup guide

This takes about 20 minutes and is free. You'll do three things:

1. Make a free Firebase project to hold the notes.
2. Paste its settings into `index.html`.
3. Put the page on GitHub Pages and share the link.

You need a Google account (for Firebase) and a GitHub account. Both are for you, the grown-up. The girls don't need any accounts.

---

## Part 1: Firebase (stores the notes)

1. Go to https://console.firebase.google.com and click **Create a project**. Name it something like `advent-calendar`. You can turn off Google Analytics.
2. **Turn on anonymous sign-in.** In the left menu, go to **Build → Authentication → Get started**. Under **Sign-in method**, choose **Anonymous**, switch it on, and click **Save**.
   This lets each phone or computer get a private ID without anyone making an account.
3. **Create the database.** Go to **Build → Firestore Database → Create database**. Pick a location near you (for example `us-east1`) and start in **production mode**.
4. **Add the security rules.** In Firestore, open the **Rules** tab. Delete what's there, paste in everything from `firestore.rules`, and click **Publish**.
5. **Get your settings.** Click the gear icon (top left) and choose **Project settings**. Under **Your apps**, click the web icon `</>`, give it a nickname, and click **Register app** (you don't need Firebase Hosting). Firebase shows a block of code with `const firebaseConfig = { ... }`. Keep that page open.

## Part 2: Paste the settings

Open `index.html` in a text editor. Near the bottom, find this block:

```js
const FIREBASE_CONFIG = {
  apiKey: "PASTE_HERE",
  ...
};
```

Replace each `PASTE_HERE` with the matching value from Firebase, then save.
These values are safe to put on a public website. The security rules and the passcode are what protect the notes.

## Part 3: Put it on GitHub Pages

1. On https://github.com, click **New repository**. Name it, for example, `advent-calendar`, and make it **Public** (free GitHub Pages needs that). Click **Create repository**.
2. Click **uploading an existing file**, drag in `index.html`, and click **Commit changes**.
   (You don't need to upload the README or the rules file.)
3. Go to **Settings → Pages**. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
4. After a minute or two, the page is live at:
   `https://YOUR-GITHUB-NAME.github.io/advent-calendar/`

## Part 4: Pick a passcode and share the link

Pick a secret passcode that's hard to guess, like `candy-cane-sleigh-47`. Each passcode makes its own private calendar, so don't use anything short or common.

Then add the passcode to the end of your link after a `#`:

```
https://YOUR-GITHUB-NAME.github.io/advent-calendar/#candy-cane-sleigh-47
```

Send that full link only to the parents of the girls taking part.
Tapping the link opens the calendar directly, and they never have to type the passcode.
If someone opens the plain link without the `#passcode` part, the page asks them for the passcode.

**Each day:** they open the same link. Suggest bookmarking it or saving it to their phone's home screen
(Safari: Share → Add to Home Screen; Chrome: ⋮ → Add to Home screen).
The page remembers who they are on that phone or computer. On a new device, or after clearing browser data, they just pick their name again.

---

## Good to know

- **The honor system:** names aren't locked to a person, so anyone in the group could tap "Switch" and pick a friend's name. It's meant for a trusted group of friends.
- **Removing a name or a note:** someone can remove their own notes from the device they wrote them on. To remove anything else, go to Firebase → Firestore Database → Data → `rooms` and delete it there.
- **Keep an eye on things:** you can read every note in Firebase → Firestore Database → Data.
- **Starting over:** change the passcode. A new passcode means a brand-new, empty calendar.
- **Cost:** a group this size stays far inside Firebase's free tier.
