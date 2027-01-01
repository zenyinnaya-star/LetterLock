# LetterLock

A live multiplayer word game where friends hide letters, sabotage each other and race to crack the vault.

**Play it:** https://letterlock-theta.vercel.app

## Screenshots

**Pick a world:** the same lock in four settings: bank, saloon, castle and interrogation room.

![LetterLock worlds](docs/screenshots/letterlock-worlds.jpg)

**Landing page**

![LetterLock landing page](docs/screenshots/letterlock-landing.png)

**Lobby:** share an invite link or QR code, add bots, and choose to play or just host.

![LetterLock lobby](docs/screenshots/letterlock-lobby.png)

**Gameplay:** a Classic round. Type a word that fits the prompt before the timer runs out.

![LetterLock gameplay](docs/screenshots/letterlock-gameplay.png)

## What it is

LetterLock is a real-time word game for game nights. Players join a room from any device, pick a hero and a class, and battle with words. Everyone sees the game update live.

**Game modes**
- **Classic:** a vault-heist word battle and the main mode. Crack the vault with words while other players try to lock you out.
- **Duel:** a 1v1 western showdown.
- **Siege:** team mode with two castles, where teamwork wins.
- **Mastermind:** a deduction mode.
- **Story (coming soon):** a turn-based adventure.

**Features**
- Host and spectator roles. The host can just host and watch, and spectators can join any time without seeing hidden letters or answers.
- Hero classes with different abilities, plus a rarity system that rewards rare and long words.
- Match recap and rivalry scoreboard for friends.
- A dictionary of about 500,000 English words.
- Works on phones and desktop.

## Tech stack

- **Front end:** Next.js, React, TypeScript, Three.js
- **Back end and database:** Supabase (PostgreSQL, Realtime) with versioned SQL migrations in `supabase/`
- **Hosting:** Vercel

## Run it locally

```bash
npm install
npm run dev
```

Add your own Supabase project keys in a `.env.local` file. Never commit keys.

## Author

Built by Zabdiel Enyinnaya, SAIT Software Development. GitHub: [zenyinnaya-star](https://github.com/zenyinnaya-star)
