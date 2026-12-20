# ✦ ZYNORA AI

**your personal assistant** — a multi-model AI workspace for conversations, voice assistance and connected productivity tools.

Live site (configured): https://aojashvishah.github.io/zynora-ai/  
Backend: https://zynora-ai-eios.onrender.com  
Repository target: https://github.com/aojashvishah/zynora-ai

## Features retained from the source project
- Firebase email/password and Google authentication; user-scoped Firestore chat history.
- Groq, OpenRouter and Gemini provider support, model discovery, manual selection and task-aware model choice.
- Chat conversations, image/document attachments, camera and gallery input.
- Voice input/output and in-page wake-word listening (now “Hey Zynora”).
- Google Workspace connection with read-only Gmail, Calendar and Drive operations.
- External Streamable HTTP MCP server connections, discovery and approval controls.
- Theme/language preferences, notifications and installable PWA shell.

## Stack
Vanilla HTML/CSS/ES modules, Node.js 20+, Express, Firebase Auth/Firestore/Admin, Google APIs.

## Local development
1. Copy `.env.example` to `.env` and fill in server-side credentials.
2. Run `npm install` then `npm start`.
3. Open the static site through a local HTTPS-capable static server. Update `API_BASE` in `app.js` if using a local backend.

## Deploy backend to Render
- Create a new **Web Service** from `aojashvishah/zynora-ai`.
- Root directory: repository root; Build command: `npm install`; Start command: `npm start`.
- Set all variables listed in `.env.example` in Render Environment.
- The service URL configured in the frontend is `https://zynora-ai-eios.onrender.com`.
- Ensure Render's service actually owns that URL; otherwise update `API_BASE` in `app.js` and `GOOGLE_REDIRECT_URI`.

## Deploy frontend to GitHub Pages
- Push the contents of this folder to repository `aojashvishah/zynora-ai`.
- In repository Settings → Pages, publish from the `main` branch and `/ (root)`.
- Confirmed GitHub Pages URL: `https://aojashvishah.github.io/zynora-ai/`. Configure this exact URL in GitHub Pages, Firebase authorized domains, Google OAuth origins, and Render environment variables.

## Firebase setup (new independent project)
1. In Firebase project `zynora-ai`, enable Authentication → Email/Password and Google providers.
2. Add the final GitHub Pages hostname under Authentication → Settings → Authorized domains.
3. Create/enable Firestore Database and publish the included `firestore.rules`.
4. In Project settings → Service accounts, generate a new private key. Put its full JSON into Render's `FIREBASE_SERVICE_ACCOUNT_JSON` environment variable. Never commit it.
5. Confirm the web app config in `app.js` matches Firebase project `zynora-ai`.

## Google Workspace OAuth (new project)
Create a new Google Cloud project / OAuth consent configuration and a **Web application** OAuth client. Add the exact callback URI:
`https://zynora-ai-eios.onrender.com/api/google/oauth/callback`
Set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_OAUTH_STATE_SECRET` (at least 32 characters) and `GOOGLE_TOKEN_ENCRYPTION_KEY` (32 random bytes encoded as 64 hex characters) in Render. Add the final frontend hostname as an authorized JavaScript origin if Google configuration requires it. Keep the app in testing until consent-screen requirements are completed.

## AI provider credentials
Create separate provider keys for this deployment and add `GROQ_API_KEY`, `OPENROUTER_API_KEY`, and `GEMINI_API_KEY` to Render. Do not place these keys in `app.js` or commit them.

## Security notes
- Firebase web `apiKey` is a client identifier, not a substitute for security rules. Do not confuse it with server secrets.
- Firebase Admin service-account JSON, AI provider keys and Google OAuth client secret must remain in Render environment variables only.
- Firestore rules are scoped to each authenticated user's own chats. Review rules before production use.
- The supplied source supports read-only Gmail, Calendar and Drive scopes. No write access is added.

## Project files
`index.html`, `app.js`, `style.css`, `server.js`, `package.json`, `firestore.rules`, `manifest.webmanifest`, `sw.js`, `public/index.html`, image assets and `.env.example`.

Developer: **SuMo 💗🧿**
