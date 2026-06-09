# 🏕️ Cottage Con

A Mistwind-themed board game companion app for cottage weekends. Built with React + Vite + Firebase.

## Features

- 🔐 Email/password login — each person has their own account
- 🎲 Game library with BoardGameGeek links and like/interest voting
- 🍲 Potluck food coordination with categories and serving sizes
- 🎒 Gear & supplies list
- 📊 Live dashboard showing who's bringing what
- 👤 Profile with photo and dietary restrictions
- ⚡ Real-time Firestore sync — all changes appear instantly for everyone

---

## First-time setup (do this once)

### 1. Install dependencies

```bash
npm install
```

### 2. Install Firebase CLI

```bash
npm install -g firebase-tools
```

### 3. Enable Email/Password auth in Firebase

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Select your **cottagecon-b8d82** project
3. Go to **Authentication → Sign-in method**
4. Enable **Email/Password**
5. Click Save

### 4. Set Firestore security rules

Go to **Firestore Database → Rules** and paste:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

This ensures only logged-in users can read or write data.

---

## Running locally

```bash
npm run dev
```

Opens at `http://localhost:5173`

---

## Deploying to Firebase Hosting

```bash
# First time: log in
firebase login

# Build and deploy in one command
npm run deploy
```

Your app will be live at:
**https://cottagecon-b8d82.web.app**

Share that URL with your group — anyone can create an account and join!

---

## Project structure

```
cottage-con/
├── public/
│   └── favicon.svg
├── src/
│   ├── App.jsx          # Full app (auth, Firestore, all views)
│   ├── main.jsx         # React entry point
│   └── index.css        # Global styles + animations
├── index.html           # HTML shell (loads fonts, Tabler icons)
├── vite.config.js       # Vite config
├── firebase.json        # Firebase hosting config
├── .firebaserc          # Firebase project alias
└── package.json
```

---

## Subsequent deploys

Any time you make changes:

```bash
npm run deploy
```

That's it — build + deploy in one step.
