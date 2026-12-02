# Common Room

A work-in-progress Firebase chat hub for real people. Live deployment: https://common-room-hub.web.app

## Status
Email/password sign-up with email verification, channels, direct messages, own-message deletion, reporting, block/unblock, owner moderation, two local solo games (number guessing and rock-paper-scissors) and free cosmetic selection are implemented. On December 1, 2026 two real verified accounts exchanged channel messages and one DM in separate sessions. Security rules are tested in the Firestore emulator; this is not a security audit. Some capabilities still need live testing. Voice/video calls are **not available**; unused experimental code is included but signaling is denied by rules. There is no currency or real-money shop, multiplayer game, native app, or guarantee of unlimited scale. Only a dark theme is currently available.

Blocks prevent new private contact under the database rules and hide blocked users' posts for the blocker; they do not stop a blocked user posting in shared channels. Moderation relies on the actual owner UID in rules; suspension restricts app database access, not Firebase Auth sign-in. The member directory is visible to verified members and is not designed for large scale. The minimal send throttle does not replace active moderation. Review privacy, abuse response, accessibility, and security before public growth.

## Run and deploy
Requires Node.js and a Firebase project on Spark. `npm ci && npm run build` builds the app. Replace `src/config.js` with your own Firebase web configuration (public client configuration, not an admin credential). Enable email/password authentication, email verification and Firestore, configure authorized domains, and replace the owner UID in the application and rules with the verified owner's Firebase Auth UID. Deploy and test security rules before hosting: `firebase deploy --only firestore:rules,hosting --project PROJECT_ID`. Do not commit passwords, tokens, service account keys, or private user data. Never link billing if you require a free-only project; free quotas can interrupt availability. See https://firebase.google.com/docs/projects/billing/firebase-pricing-plans and https://firebase.google.com/docs/firestore/quotas.

## Tests
With Java available: `firebase emulators:exec --project demo-commonroom --only firestore 'node --test test/rules.test.js'`. Twelve rule tests passed on December 1, 2026; emulator identities are simulated. Test real verified users, private data isolation, moderation, persistence and abuse defenses again after any changes.
# Common Room

A work-in-progress Firebase chat hub for real people. Live deployment: https://common-room-hub.web.app

## Status
Email/password sign-up with email verification, channels, direct messages, own-message deletion, reporting, block/unblock, owner moderation, a solo number-guessing game and free cosmetic selection are implemented. On December 1, 2026 two real verified accounts exchanged channel messages and one DM in separate sessions. Security rules are tested in the Firestore emulator; this is not a security audit. Some capabilities still need live testing. Voice/video calls are **not available**; unused experimental code is included but signaling is denied by rules. There is no currency or real-money shop, multiplayer game, native app, or guarantee of unlimited scale. Only a dark theme is currently available.

Blocks prevent new private contact under the database rules and hide blocked users' posts for the blocker; they do not stop a blocked user posting in shared channels. Moderation relies on the actual owner UID in rules; suspension restricts app database access, not Firebase Auth sign-in. The member directory is visible to verified members and is not designed for large scale. The minimal send throttle does not replace active moderation. Review privacy, abuse response, accessibility, and security before public growth.

## Run and deploy
Requires Node.js and a Firebase project on Spark. `npm ci && npm run build` builds the app. Replace `src/config.js` with your own Firebase web configuration (public client configuration, not an admin credential). Enable email/password authentication, email verification and Firestore, configure authorized domains, and replace the owner UID in the application and rules with the verified owner's Firebase Auth UID. Deploy and test security rules before hosting: `firebase deploy --only firestore:rules,hosting --project PROJECT_ID`. Do not commit passwords, tokens, service account keys, or private user data. Never link billing if you require a free-only project; free quotas can interrupt availability. See https://firebase.google.com/docs/projects/billing/firebase-pricing-plans and https://firebase.google.com/docs/firestore/quotas.

## Tests
With Java available: `firebase emulators:exec --project demo-commonroom --only firestore 'node --test test/rules.test.js'`. Twelve rule tests passed on December 1, 2026; emulator identities are simulated. Test real verified users, private data isolation, moderation, persistence and abuse defenses again after any changes.
