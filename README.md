# Mr.rez AI
Single-service web app: Express serves the web UI and proxies AI requests. API keys remain server-side.

## Deploy (phone-friendly, Render)
1. Upload this folder as a GitHub repository (GitHub website works on mobile; create repository and upload files).
2. In Render, create **New Web Service**, connect the repository.
3. Build command: `npm install`; start command: `npm start`.
4. Add environment variables in Render dashboard: `AI_API_KEY` (secret key from an AI provider), `AI_API_URL` (provider-compatible chat completions URL, default OpenAI), and `AI_MODEL` (model supported by your provider).
5. Deploy. Open the generated `https://...onrender.com` URL. Chat endpoint defaults to same-origin `/api/chat`; no manual endpoint setup needed.
6. Optional health check: open `/api/health`. It reports if key is configured, not the key itself.

## Local test
- Node.js 18+ required.
- `npm install`
- copy `.env.example` to `.env`, set AI_API_KEY
- `npm start`, open `http://localhost:3000`

## Features / limitations
- Responsive chat UI, local browser history, Markdown skill imports, configurable endpoint, backend proxy.
- Skill documents are sent as context with chat requests (bounded size/count).
- Google login is not implemented yet; Firebase Auth requires a project and OAuth setup.
- Chats and imported skills are local to each browser/device, not synced to a server/account.
- Do not share or commit API keys; put secrets in hosting environment variables only. AI API usage can incur costs; configure provider spending limits.
