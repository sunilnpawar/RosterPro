# 📅 RosterPro — Real-time Team Roster with Firebase

A zero-dependency, single-file roster management app with **real-time sync** via Firebase Realtime Database. Deploy on GitHub Pages in minutes.

---

## 🚀 Step 1 — Deploy to GitHub Pages

1. Create a new GitHub repo (e.g. `my-roster`)
2. Upload `index.html` to the root
3. Go to **Settings → Pages → Source → `main` branch → `/root`** → **Save**
4. Your app is live at: `https://<username>.github.io/<repo-name>/`

---

## 🔥 Step 2 — Set up Firebase (5 minutes)

### 2a. Create a Firebase Project
1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add project** → give it a name → Continue
3. Disable Google Analytics (optional) → **Create project**

### 2b. Create a Realtime Database
1. In your project, click **Build** → **Realtime Database**
2. Click **Create database**
3. Choose a region → **Next**
4. Select **"Start in test mode"** → **Enable**

### 2c. Get your Web App config
1. Click the ⚙️ gear icon → **Project settings**
2. Scroll to **Your apps** → click **Add app** → choose **Web** (`</>`)
3. Register the app (any nickname) → copy the `firebaseConfig` values

### 2d. Connect in the app
When you open the app, a setup screen will ask for:
- **API Key** → `apiKey` from firebaseConfig
- **Auth Domain** → `authDomain`
- **Database URL** → `databaseURL` (e.g. `https://your-project-default-rtdb.firebaseio.com`)
- **Project ID** → `projectId`
- **Your display name** → shown as "online" to teammates

Click **Connect & Launch** — your credentials are saved in the browser so you only do this once.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔴 Real-time sync | All users see changes instantly, no refresh |
| 🟢 Online presence | See who else is viewing the roster live |
| 📅 Month navigation | Plan any month, past or future |
| 👥 Team management | Add/remove members, synced to all users |
| 🏢 7 locations | Juhu, Kharghar, Juhu/Kharghar, Leave, Weekly Off, Holiday, Business Travel |
| ⚡ Bulk assign | Set entire week for one or all members |
| 🎉 Holiday toggle | Double-click any date to mark/unmark holiday |
| 📊 Stats bar | Per-member Juhu/Kharghar/Leave counts |
| 🔍 Filters | Filter grid by member or location |
| ⬇️ Export CSV | Download month roster as spreadsheet |
| 💾 Auto-reconnect | Firebase config saved, reconnects on next visit |

---

## 🔒 Security (for production)

The app runs in Firebase **test mode** (open access). For a real team, add security rules:

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

To restrict to authenticated users only, enable **Firebase Authentication** and update rules accordingly.

---

## 📁 Files

```
/
├── index.html    ← entire app (Firebase SDK loaded from CDN)
└── README.md
```

No Node.js. No npm. No build step. Pure HTML + Firebase SDK via CDN.
