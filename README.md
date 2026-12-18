# Anonymous-Talk

A web-based anonymous chat and interactive prototype where users can join chat rooms, interact with others, write diaries, play mini-games, and explore rewards without revealing their real identity.

## Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript
- **Realtime Database / BaaS:** Firebase Realtime Database (JS SDK v10.7.1 via gstatic CDN)
- **Client-side Storage:** Browser `localStorage` (`chatUsername`, generated `userId`, and friends list)
- **Development Environment:** VS Code (Live Server on port `5501`)

## Key Features
- **Anonymous Chat & Rooms:** Create rooms, chat in real time, and optionally lock rooms.
- **User Entry & Friends:** Nickname-based entry (`chatUsername` / auto-generated `userId`) and a friends tab.
- **Diary & Mini-Game:** Diary UI and browser mini-game assets (`dino.png`).
- **Shop & Rewards:** Reward/avatar assets (`assets/shop`, `assets/avatar`).

## How to Run Locally
1. Clone or download the repository and open it in **VS Code**:
   ```bash
   git clone [https://github.com/kxtasc/Anonymous-Talk.git]
   (https://github.com/kxtasc/Anonymous-Talk.git)

Run with Live Server (port 5501) or open index.html in a browser. Requires internet access for Firebase SDK and Realtime Database.
## Security & Privacy Notes
Authentication Limitations: Uses client-side identifiers (chatUsername, userId in localStorage) rather than full server-side authentication.

Firebase Configuration & Rules: Frontend firebaseConfig is public by design; data security depends on Firebase Realtime Database Security Rules.

Input Sanitization & XSS: Sanitize and escape user-generated content (messages, usernames, diary entries) to reduce XSS risk.

Room Locks: Avoid relying solely on client-side storage or validation for sensitive room passwords in production.

## Disclaimer
Educational and portfolio prototype only; not hardened for production use with sensitive personal data.
