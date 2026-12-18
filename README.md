# Anonymous-Talk

A web-based anonymous chat and interactive platform designed for users to join chat rooms, interact with others, write diaries, play mini-games, and redeem rewards without revealing their real identities.

## Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript
- **Realtime Database / BaaS:** Firebase Realtime Database (JS SDK v10.7.1 via gstatic CDN)
- **Client-side Storage:** Browser `localStorage` (used for storing session/display states such as `chatUsername`, generated `userId`, and friends list)
- **Development Environment:** VS Code (Live Server configured on port `5501`)

## Key Features
- **Anonymous Chat & Rooms:** Create chat rooms, communicate in real time, and optionally lock rooms for privacy.
- **User Entry & Friends:** Simple nickname-based entry (`chatUsername` / auto-generated `userId`) and a friends list tab.
- **Diary & Mini-Game:** Interactive diary feature and a browser-based mini-game (`dino.png`).
- **Shop & Rewards:** In-app shop/reward assets (`assets/shop`, `assets/avatar`).

## How to Run Locally
1. Clone or download this repository:
   ```bash
   git clone [https://github.com/kxtasc/Anonymous-Talk.git](https://github.com/kxtasc/Anonymous-Talk.git)

   Open the project folder in VS Code.

Start the project using the Live Server extension (configured to run on port 5501), or open index.html directly in your web browser.
(Note: An active internet connection is required to load the Firebase SDK and connect to the Realtime Database.)

Security & Privacy Notes
Authentication Limitations: This prototype relies on client-side identifiers (chatUsername and randomly generated userId stored in localStorage) rather than a full server-side authentication system.

Firebase Configuration & Rules: Although Firebase client configuration (firebaseConfig) is visible on the frontend by design, actual data protection depends strictly on Firebase Realtime Database Security Rules. Ensure rules are properly configured to prevent unauthorized read/write access.

Input Sanitization & XSS: When extending this project, user-generated content (chat messages, usernames, diary entries) should be properly sanitized/escaped to mitigate Cross-Site Scripting (XSS) risks.

Room Locks: Avoid storing or validating sensitive room passwords solely on the client side in a production environment.

Disclaimer
This project is developed solely for educational and portfolio purposes as a prototype web application. It is not hardened for production use with sensitive personal data.
