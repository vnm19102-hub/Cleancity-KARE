# 🚀 CleanCity Deployment Guide

## Fastest: Netlify (2 minutes)
1. Go to netlify.com → Sign up free
2. Click "Deploy manually"
3. Drag and drop `index.html`
4. Get live URL instantly

## GitHub Pages
1. Push to GitHub (already done!)
2. Repo Settings → Pages → Deploy from branch → main → / (root)
3. Site live at `https://vnm19102-hub.github.io/Cleancity-KARE`

## VS Code Local Development
1. Install **Live Server** extension in VS Code
2. Open `index.html`
3. Right-click → "Open with Live Server"
4. App runs at `http://127.0.0.1:5500`

## Firebase Setup (already configured)
- Project: cleancity-kare1
- Auth: Enable Email/Password + Google in Firebase Console
- Firestore: Create database with security rules (see README)
- Admin account: Create in Firebase Auth → admin@cleancity.com

## Firestore Security Rules
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{id}  { allow read, write: if request.auth != null; }
    match /posts/{id}  { allow read: if true; allow write: if request.auth != null; }
    match /tokens/{id} { allow read, write: if request.auth != null; }
  }
}
```
