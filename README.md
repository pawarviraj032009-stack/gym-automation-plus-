# IronPulse Gym Manager

Single-page gym management app (members, QR registration and check-in, plans, payments, reminders log, reports).

## Run
Open `index.html` in a browser, or host it with GitHub Pages (steps below).

## Important limits
- Data is saved in the browser (localStorage) on each device. It is not shared between devices.
- WhatsApp, Razorpay, Supabase, email and Google Sheets are NOT connected. Reminders are logged as simulated only.
- The Owner/Receptionist/Trainer switch is a demo, not real login. Anyone with the link can open the app.
- Camera QR scanning needs https (GitHub Pages is https) and a browser that supports BarcodeDetector (Chrome on Android works).

## Deploy on GitHub Pages
1. Create a new repository on github.com.
2. Upload these files (index.html, README.md, .nojekyll).
3. Settings -> Pages -> Source: Deploy from a branch -> main -> / (root) -> Save.
4. Open https://YOUR-USERNAME.github.io/REPO-NAME/ after a minute.
