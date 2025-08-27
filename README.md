# JoyScores — Firebase Hosting + Firestore (5 Courts)

Pre-wired for **joyscores-fc3c4**. Controllers write to `/courts/courtN`, Live pages subscribe in realtime.

## Quick start
1) Install CLI: `npm i -g firebase-tools`
2) Login/target: `firebase login && firebase use joyscores-fc3c4`
3) In console, enable Firestore + Anonymous Auth
4) Deploy: `firebase deploy --only firestore,hosting`

## Dev with emulators
`firebase emulators:start --only hosting,firestore` → open http://localhost:5000

## Notes
- Public reads; writes require auth (pages use anonymous auth). Tighten rules if needed.
- LocalStorage fallback mirrors the Firestore payload.

Generated 2025-08-27T05:03:52.409554
