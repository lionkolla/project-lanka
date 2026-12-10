# Project Lanka (ලංකා vs මිනිස්සු)

A Sri Lankan take on *Project Planet: Earth vs Humanity*. One side plays Mother Lanka and unleashes dengue, floods, drought and sena worms. The other side (Government, Mudalali, Media, Doctors, Public) must keep the people alive for 8 seasons and finish with the most power.

Modes: solo vs AI, pass-and-play on one phone, and online rooms (Firebase Realtime Database).

Game By LioNKoLLA

## Online setup
1. Create a Firebase **Realtime Database**.
2. Rules: `{ "rules": { "rooms": { ".read": true, ".write": true } } }`
3. Put your web config into `FIREBASE_CONFIG` near the bottom of `index.html` (needs `databaseURL`), or paste it in the game the first time you open **Online room**.
4. Host on GitHub Pages (Settings, Pages, deploy from `main` / root) or Vercel.

The host's phone runs the game. Empty seats are played by AI.

## Online polish
- If the host drops, the next player in the room becomes host after 5 seconds and the game continues from the start of the current season.
- Players who lose connection are reconnected automatically; absent seats get an AI pick so nobody waits.
- Room chat with quick Sinhala-style reactions, and a Leave button during the game.

## District map
Sri Lanka is split into 9 districts. Lanka picks where each disaster hits (epicenter); humans with clean-up/help cards choose where to send help. Helped districts get a green dashed shield that cuts the next strike there by 30%. Tap any district on the map to see its levels.

## Languages
English, Sinhala (සිංහල) and Tamil (தமிழ்). Use the EN / සිං / தமிழ் switch on the title, setup and online screens. The choice is saved on the phone. In online rooms each player can use their own language: the host sends English text and every phone translates it locally.
