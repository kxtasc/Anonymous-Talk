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
   git clone [https://github.com/kxtasc/Anonymous-Talk.git]
            (https://github.com/kxtasc/Anonymous-Talk.git)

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

วิธีรันในเครื่อง (How to Run Locally)
โคลนหรือดาวน์โหลดรีโพซิทอรีนี้:

Bash
git clone https://github.com/kxtasc/Anonymous-Talk.git
เปิดโฟลเดอร์โปรเจกต์ใน VS Code

เริ่มรันโปรเจกต์โดยใช้ส่วนขยาย Live Server (ตั้งค่าไว้ที่พอร์ต 5501) หรือเปิดไฟล์ index.html ในเว็บเบราว์เซอร์โดยตรง (หมายเหตุ: ต้องเชื่อมต่ออินเทอร์เน็ตเพื่อโหลด Firebase SDK และเชื่อมต่อกับ Realtime Database)

ข้อควรระวังด้านความปลอดภัยและความเป็นส่วนตัว (Security & Privacy Notes)
ข้อจำกัดด้านการยืนยันตัวตน: ต้นแบบนี้ใช้ตัวระบุฝั่งไคลเอนต์ (chatUsername และ userId ที่สุ่มสร้างและเก็บไว้ใน localStorage) แทนระบบยืนยันตัวตนฝั่งเซิร์ฟเวอร์แบบเต็มรูปแบบ

การตั้งค่าและกฎของ Firebase: แม้ค่าการตั้งค่าฝั่งไคลเอนต์ของ Firebase (firebaseConfig) จะมองเห็นได้บนฟรอนต์เอนด์ตามปกติ แต่การปกป้องข้อมูลจริงขึ้นอยู่กับกฎความปลอดภัยของ Firebase Realtime Database (Security Rules) เป็นหลัก ควรตั้งค่ากฎให้เหมาะสมเพื่อป้องกันการอ่านหรือเขียนข้อมูลโดยไม่ได้รับอนุญาต

การทำความสะอาดข้อมูลอินพุตและ XSS: เมื่อต่อยอดโปรเจกต์นี้ เนื้อหาที่ผู้ใช้สร้าง (เช่น ข้อความแชท ชื่อผู้ใช้ บันทึกไดอารี่) ควรถูกทำความสะอาดหรือเข้ารหัสอักขระอย่างเหมาะสม เพื่อลดความเสี่ยงจากช่องโหว่ Cross-Site Scripting (XSS)

การล็อกห้อง: หลีกเลี่ยงการจัดเก็บหรือตรวจสอบรหัสผ่านของห้องที่เป็นความลับบนฝั่งไคลเอนต์เพียงอย่างเดียวในสภาพแวดล้อมการใช้งานจริง
ข้อจำกัดความรับผิดชอบ (Disclaimer)
โปรเจกต์นี้พัฒนาขึ้นเพื่อวัตถุประสงค์ด้านการศึกษาและพอร์ตโฟลิโอเท่านั้น ในรูปแบบเว็บแอปพลิเคชันต้นแบบ และยังไม่ได้ผ่านการทำฮาร์ดเดนนิง (hardening) สำหรับนำไปใช้งานจริงกับข้อมูลส่วนบุคคลที่มีความละเอียดอ่อน
