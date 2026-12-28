# DPlan

Open `Dplan.html` directly or serve this folder with any static web server:

```bash
python3 -m http.server 4173
```

Then visit `http://localhost:4173/`.

## Firebase security

Deploy the included Firestore rules before enabling cloud sync:

```bash
firebase deploy --only firestore:rules
```

Only an authenticated Firebase user can read or write their own `users/{uid}` document.
The browser API key is not a secret; Firestore security rules are the authorization boundary.

In Firebase Authentication settings, add only the exact production and localhost domains
that should be allowed to sign in. Do not add wildcard domains.