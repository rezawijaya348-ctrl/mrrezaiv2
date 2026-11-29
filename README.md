# Mr.rez AI - Cloudflare Worker + Workers AI

## Deploy
1. Upload/replace these files in the GitHub repository root: `index.html`, `worker.js`, `wrangler.jsonc`, `package.json`, `README.md`.
2. In Cloudflare Workers dashboard, open worker `mrrezaiv2` > Settings > AI. Ensure Workers AI is enabled / binding `AI` exists as defined in wrangler.jsonc.
3. Deploy from Git integration or run `npm install` and `npm run deploy` in Wrangler-capable environment.
4. Test `/api/health` and then chat. Workers AI availability/limits depend on account and plan.

The frontend sends imported Markdown skills along with chat context. Skill files are stored locally in the browser; do not upload sensitive documents.
Google login is not included in this deployment; it requires Firebase Authentication configuration and trusted OAuth settings.
