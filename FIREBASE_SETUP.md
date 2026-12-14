# Firebase setup for the Dulcis service desk

The service page works immediately with browser LocalStorage. Cloud sync is optional and remains off until the Firebase web app configuration below is added. There are no project keys or service-account secrets in this repository.

## Configure a demo Firebase project

1. Create a Firebase project and register a Web app.
2. Create a Cloud Firestore database.
3. In Authentication, enable **Anonymous** sign-in.
4. Copy the Web app's public config object into `firebase-config.js` as shown in that file. The web config is public; Firestore security rules, not secrecy of the API key, control data access.
5. In Firestore Rules, use this minimum authenticated demo rule:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /dulcisInFundo/{document} {
      allow read, write: if request.auth != null;
    }
  }
}
```

6. Deploy the rules, then reload `servis.html`. The header should show **Firebase live sync · local backup saved**.

The dashboard writes its current service state to the `dulcisInFundo/serviceState` document. Firestore listeners push changes between open browsers; LocalStorage is maintained as a same-device fallback.

## Demo security note

Anonymous authentication permits any visitor to this public dashboard to sign in anonymously. The example rule therefore allows any visitor who can load the site to read and modify the demo document. Use only fictional/demo data. For real restaurant operations, replace anonymous sign-in and the example rule with named staff accounts, allowlisted user IDs, and an appropriate access model before entering business or customer data.

Firebase setup needs the project's `apiKey`, `authDomain`, `projectId`, and `appId`. Never add a service-account JSON key or other server credential to a GitHub Pages repository.
