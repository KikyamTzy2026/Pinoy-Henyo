# 🇵🇭 Pinoy Henyo – 2 Player (Pure Peer-to-Peer)

Real-time 2-player Pinoy Henyo game. **No backend, no Firebase, no login.**  
Just static files → deploy to **Vercel** and play.

Uses **PeerJS** (free public signaling server) for true peer-to-peer WebRTC data channels.

## Features

- Nickname popup → **Name and Play!**
- Create / Join room via shareable PeerJS room code
- Role selection (Guesser / Answerer) – boxes gray out once taken
- Classic rules: Answerer sees the word, answers only **Oo / Hindi / Pwede**
- 2-minute timer
- Random Filipino + foreign country/place words
- Timeout → random Tagalog roast + Restart / Exit
- Restart → back to role selection  
  Exit → main menu
- Leaderboard Top 3 (stored locally per device – pure P2P)

## Deploy to Vercel (only thing needed)

1. Upload the whole folder to GitHub **or** just drag-and-drop into Vercel
2. Framework: **Other** (or leave empty)
3. Build command: none  
   Output directory: `.`
4. Deploy!

That’s it. No environment variables, no database, no server.

## How to play

1. Both players open the site
2. Enter nickname
3. One clicks **Create Room** → copies the long code
4. Friend pastes the code in **Join Room**
5. Both choose roles (Guesser / Answerer)
6. Click **Start Game**
7. Guesser asks questions, Answerer replies Oo/Hindi/Pwede
8. Guesser types the answer and hits **Guess!**

Enjoy! 🎉
