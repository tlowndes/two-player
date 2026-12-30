# Two-Player

One question a day for two people. Neither answer shows until you've both sent yours.

A static page (`index.html`) for GitHub Pages, with Firebase Firestore syncing the two phones and handling Google sign-in.

## Setup

1. Create a Firebase project and a Firestore database.
2. Authentication > Sign-in method: turn on Google.
3. Authentication > Settings > Authorised domains: add `tlowndes.github.io`.
4. Put your web config in `config.js`.
5. Publish `firestore.rules` (Firestore > Rules).
