# HDIMS - Health Data Information & Management System
Mobile-first web app (installable as PWA) that digitises health-scheme data across 4 administrative levels
(Country > State > District > Block) with real-time policy monitoring for Super Admins.

## Roles
| Role | Can do |
|---|---|
| Block officer | Submit monthly scheme data for own block |
| District / State officer | View performance of everything under them |
| Super Admin | National dashboard, "needs attention" alerts, issue policy interventions |

## Firestore schema
- `units/{id}` : `name, level (1-4), parent`  (hierarchy via parent pointer)
- `schemes/{id}` : `name, target` (monthly target per block)
- `records/{id}` : `unit, scheme, month (YYYY-MM), count, by, at`
- `interventions/{id}` : `unit, scheme, note, status (Open/Acknowledged), by, at`
- `users/{uid}` : `name, role (super/state/district/block), unit`

## Security
- No default usernames or passwords. On first launch (demo mode) the app asks you to create the Super Admin account.
- Passwords are salted and hashed with PBKDF2-SHA256 (100,000 iterations) - never stored in plain text.
- Login lockout for 30 seconds after 5 failed attempts; sessions end after 10 minutes of inactivity; session is never persisted.
- Role is re-checked before every write (only Block officers submit data, only Super Admin intervenes or manages users).
- All user-provided text is HTML-escaped (XSS protection) and numeric input is range-checked.
- Audit log of logins, submissions, interventions, exports and account changes (Super Admin only).
- Firebase mode: authentication by Firebase Auth and access enforced by `firestore.rules`.
- Note: demo mode keeps data in the browser for demonstration; production use needs the Firebase mode.

## Run
- **Demo mode:** open `index.html`, create the Super Admin account, then add Block/District/State officers from the Users tab.
- **Firebase mode:** create a Firebase project, enable Firestore + Email/Password Auth, paste config in `firebase-config.js`,
  publish `firestore.rules`, create users in Auth plus matching `users/{uid}` docs. Log in as Super Admin and tap "Load sample hierarchy".
  Dashboards update live through Firestore `onSnapshot`.
