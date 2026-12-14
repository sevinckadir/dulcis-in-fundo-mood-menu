# Firebase Cloud Firestore

Firebase is configured for this project.

- Project: `dulcis-in-fundo-6c3bd`
- Database: Cloud Firestore, Standard edition, `europe-west3` (Frankfurt)
- Web app: Dulcis in Fundo Website
- Sign-in: Google, limited by Firestore rules to the verified project owner account
- Site origin authorized for OAuth: `sevinckadir.github.io`

The service dashboard offers **Sign in with Google**. After signing in with the owner Google account, the dashboard syncs the `dulcisInFundo/serviceState` document in real time and keeps a LocalStorage copy as a same-browser fallback. Other Google accounts cannot read or write the Firestore document; they can still use the local-only dashboard.

The browser configuration in `firebase-config.js` is Firebase's public Web app config, not a service credential. Firestore Security Rules enforce access. Never add a service-account JSON key or private server credential to this public repository.

This is a university demo. Do not enter real customer payment details or other sensitive data.
