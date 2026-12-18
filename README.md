# JARVIS: your own app (free)

Your own JARVIS app with his own icon on your phone and laptop. Separate from Claude, free to run.

- Talks hands-free while open: tap once to wake him, then just talk.
- Remembers you, tracks your $10K mission and your tasks. Everything is saved on your device only.
- Brain: Google Gemini's free tier (or your Claude key, if you add credit later).
- Not included: calling or notifying you while the app is closed. That needs a paid server (see the phone version).

## Setup (about 15 minutes)

### 1. Free brain: Gemini API key
1. Open aistudio.google.com/apikey and sign in with your Google account.
2. Click Create API key. Copy it into your notes file. Don't share it.

### 2. Put the app online for free (GitHub Pages)
1. On github.com click New repository. Name it `jarvis`, choose **Public** (free Pages needs public; your keys are NOT in these files), and create it.
2. Click "uploading an existing file" and drag in these 5 files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png. Click Commit.
3. Settings → Pages → Source: "Deploy from a branch" → Branch: main, folder: / (root) → Save.
4. Wait a minute or two. Your app is at: https://YOUR-GITHUB-NAME.github.io/jarvis/

### 3. Install it on your phone
- Android (Chrome): open the link → menu (three dots) → Install app / Add to Home screen.
- iPhone (Safari): open the link → Share → Add to Home Screen.
- Laptop (Chrome or Edge): open the link → click the install icon in the address bar.

### 4. Connect his brain
Open JARVIS → Settings → Brain: Google Gemini → paste your key → Save. Allow the microphone when asked. Tap anywhere, and talk.

## Tips
- Voice: Settings → Voice → try each, then lower "Depth" for a deeper voice. Device voices vary by phone.
- Listening accent: try "English (India / Pakistan)" if he mishears you.
- Hands-free listening works best in Chrome (Android, Windows, Mac). On iPhone, use the keyboard's mic if listening doesn't start.
- If he says the model name isn't working, open aistudio.google.com, copy a current "Flash" model name, and put it in Settings → Gemini model.
- Free tier limits: if he says he hit his limit, wait a minute.
