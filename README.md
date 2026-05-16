# StudyNotes — Firebase + React (Vite)

## Setup Instructions

### 1. Install dependencies
```
npm install
```

### 2. Run locally
```
npm run dev
```
Then open http://localhost:5173

### 3. Deploy to Firebase Hosting
```
npm install -g firebase-tools
firebase login
firebase init        ← choose Hosting, select your project (studynotes-307c7)
                       set public folder to: dist
                       configure as SPA: Yes
npm run build
firebase deploy
```
Your app will be live at: https://studynotes-307c7.web.app

---

## Firebase Console Setup (Required)

Go to https://console.firebase.google.com → studynotes-307c7

### Enable Authentication
- Authentication → Sign-in method → Enable "Email/Password"

### Enable Firestore
- Firestore Database → Create database → Start in test mode

### Firestore Security Rules (paste this)
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth.uid == userId;
    }
    match /classes/{classId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update: if request.auth != null;
    }
  }
}
```

---

## What's Built

- ✅ Sign up with track selection (School / University)
- ✅ Login / Logout
- ✅ Dashboard with sidebar
- ✅ Create a class (you become Admin)
- ✅ Discover & search all classes
- ✅ Request to join a class
- ✅ User data saved to Firestore
- ✅ Glassmorphism UI

## Firestore Collections

- `users/{uid}` — displayName, email, track, role
- `classes/{id}` — name, subject, description, adminId, memberIds[], pendingIds[]
