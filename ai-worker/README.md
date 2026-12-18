# GLA Assistant AI (Cloudflare Worker)

This small server lets the website chatbot answer questions with Claude. It keeps the
Anthropic API key secret: the key lives only in Cloudflare, never in the website files.

How it works: the chatbot answers common questions itself. When it has no built-in answer, it sends the
question, the recent chat and the text of the website pages to this Worker. The Worker calls Claude
(`claude-opus-5-5`) and returns a short answer based only on the website.

## One-time setup

1. Create a free Cloudflare account at https://dash.cloudflare.com/sign-up.
2. Create an Anthropic API key at https://platform.claude.com (Settings → API keys) and add billing credit.
3. On your computer, in this `ai-worker` folder:

   ```bash
   npm install
   npx wrangler login                          # opens the browser to sign in to Cloudflare
   npx wrangler secret put ANTHROPIC_API_KEY   # paste the key when asked; it is stored encrypted in Cloudflare
   npx wrangler deploy
   ```

   `deploy` prints the Worker address, for example `https://gla-assistant.<your-subdomain>.workers.dev`.
4. Open `script.js` in the website and set
   `const ACADEMY_AI_ENDPOINT='https://gla-assistant.<your-subdomain>.workers.dev';`
   then bump the `?v=` version in every page and publish the site.

## Allowed websites

Only the sites listed in `ALLOWED_ORIGINS` in `wrangler.toml` can use the Worker. It already lists the GitHub Pages
address and `localhost:8000` for testing. If the school gets its own domain, add it (for example
`https://gloriouslifeacademy.org`) and run `npx wrangler deploy` again.

## Cost and safety

- Each answer is one Claude request. Common questions are answered by the website itself and cost nothing.
- Set a monthly spend limit for the key in the Claude Console so costs can never run away.
- Never paste the API key into `script.js`, `chatbot.js`, any HTML page or a commit.
- To switch the AI off, set `ACADEMY_AI_ENDPOINT` back to `''`. The chatbot keeps working with its built-in answers.
