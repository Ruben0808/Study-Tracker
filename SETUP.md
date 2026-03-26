# StudyTrack — Firebase Setup Guide

Follow these steps to connect the app to Firebase (auth + database).
Total time: ~10 minutes.

---

## Step 1 — Create a Firebase Project

1. Go to https://console.firebase.google.com
2. Click **Add project**
3. Give it a name (e.g. `study-tracker`)
4. Disable Google Analytics (optional) → **Create project**

---

## Step 2 — Enable Authentication

1. In the left sidebar → **Build** → **Authentication** → **Get started**
2. Click the **Sign-in method** tab
3. Enable **Email/Password** → Save
4. Enable **Google** → add a support email → Save

---

## Step 3 — Create a Firestore Database

1. In the left sidebar → **Build** → **Firestore Database** → **Create database**
2. Choose **Start in production mode** → select a region → **Done**
3. Once created, go to the **Rules** tab and paste:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      match /sessions/{sessionId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

4. Click **Publish**

---

## Step 4 — Get Your Firebase Config

1. In the top-left, click the **gear icon** → **Project settings**
2. Scroll down to **Your apps** → click the **</>** (Web) icon
3. Register the app with any nickname (e.g. `study-tracker-web`)
4. Copy the `firebaseConfig` object — it looks like:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:123...:web:abc..."
};
```

---

## Step 5 — Paste Config into Index.html

Open `Index.html` and find this section near the bottom (inside the `<script>` tag):

```js
const firebaseConfig = {
  apiKey:            "YOUR_API_KEY",
  authDomain:        "YOUR_PROJECT.firebaseapp.com",
  ...
};
```

Replace all the placeholder values with your actual values from Step 4.

---

## Step 6 — Add Authorized Domains (for Google Sign-In)

1. Firebase Console → **Authentication** → **Settings** → **Authorized domains**
2. `localhost` should already be listed (for local development)
3. When you deploy, add your live domain here too

---

## Step 7 — Run the App

Google Sign-In requires the page to be served over HTTP/HTTPS — it will **not** work when opened directly as a `file://` URL.

**Option A — VS Code Live Server** (recommended for development)
- Install the "Live Server" extension in VS Code
- Right-click `Index.html` → **Open with Live Server**
- Opens at `http://127.0.0.1:5500`

**Option B — Python**
```bash
cd "path/to/Study Tracker Website"
python3 -m http.server 8080
# Open http://localhost:8080
```

**Option C — Node.js serve**
```bash
npx serve "path/to/Study Tracker Website"
```

**Option D — Firebase Hosting** (free, production-ready)
```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # set public dir to "." or current folder
firebase deploy
```

---

## Firestore Data Model

```
/users/{uid}
  email: string
  displayName: string
  createdAt: timestamp

/users/{uid}/sessions/{sessionId}
  subject:   string       -- e.g. "Mathematics"
  duration:  number       -- seconds
  startTime: timestamp
  endTime:   timestamp
  date:      string       -- "YYYY-MM-DD"  (used for daily queries)
  userId:    string
```

---

## Keyboard Shortcuts

| Key     | Action       |
|---------|-------------|
| `Space` | Start / Stop |
| `R`     | Reset timer  |
| `L`     | Mark a lap   |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Google sign-in popup closed / blocked | Serve via `localhost`, not `file://` |
| "Firebase: Error (auth/invalid-credential)" | Double-check email/password |
| Sessions not loading | Check Firestore security rules (Step 3) |
| Charts show "No data" | Complete at least one session first |
| Firestore index error in console | Click the auto-generated link in the console to create the index |
