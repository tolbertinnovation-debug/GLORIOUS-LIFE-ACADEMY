# Glorious Life Academy

Responsive static website for Glorious Life Academy, a school serving learners from Nursery (ABC) to 9th Grade. All content is based on the supplied academy brief.

## Pages

- `index.html` — home page with animated "ABC to 9th Grade" learning journey and interactive educational values
- `academics.html` — class levels (Nursery, K1, K2, Grades 1–9) and an interactive explorer for the four learning stages; link to a stage with `academics#early`, `#lower`, `#upper` or `#junior`
- `about.html`, `governance.html`, `commitment.html`, `sponsor.html`
- `gallery.html` — Student Life photo gallery with category filters and a keyboard/swipe-friendly lightbox
- `admissions.html` — admissions steps, classes offered, FAQ, and a WhatsApp enquiry form
- `leadership.html` — searchable, filterable leadership directory (Board of Directors / Administration)
- `404.html` — custom not-found page (served automatically by Vercel)

## Running

The site uses clean addresses without `.html` (for example `/about`, `/academics#junior`). The site is hosted on Vercel, where `cleanUrls` in `vercel.json` serves `about.html` at `/about` and redirects old `.html` links to the clean address. To preview locally, use a server that does the same, such as `npx serve .` (a plain `python3 -m http.server` will not find `/about`). Always link pages without `.html` and the home page as `./`.

The site's domain is **www.gloriouslifeacademyliberia.org**, connected in the Vercel project's Domains settings. There is no build step and no external runtime dependency. Vercel publishes the site from the main branch.

When `styles.css` or `script.js` change, bump the `?v=` query string in every page so browsers fetch the new version.

## Assets

Logo, leadership portraits, and student photographs in `assets/` were supplied by the Academy. `assets/photos/` holds web-optimised versions of the supplied school photos: a full-size JPEG (max 1600px) and a `-sm` version (max 760px) used through `srcset` on phones. ## WhatsApp enquiries

Set `ACADEMY_WHATSAPP` at the top of `script.js` to the Academy's WhatsApp number (digits with country code, e.g. `231771234567`). This turns on the enquiry form, the WhatsApp contact card, and the "Prefer a person?" handoff from the assistant. While it is empty, WhatsApp links stay hidden and the form explains that enquiries are not available yet.

Animations are CSS/vanilla JS only and switch off automatically for visitors who prefer reduced motion.

## GLA Assistant (chatbot)

`chatbot.js` adds the school assistant to every page. It runs in the browser and answers in three layers. AI answers come from the Vercel Function in `api/chat.js`:

1. **Curated answers** (`INTENTS` and `PEOPLE` in `chatbot.js`) for the most common questions: classes and grades, admissions, fees (no prices), each leader by name or role, values, mission, commitments, sponsor, uniform, P.E. and more.
2. **Website search**: anything else is looked up in the text of every page on the site (fetched and indexed when the chat opens), and the best matching passage is shown with a link to its page. New content added to any page is picked up automatically.
   Questions without a curated answer go to AI through `/api/chat` (a Vercel Function), which keeps the API key secret: Grandpa AI when `GRANDPA_API_KEY` is set, otherwise Claude when `ANTHROPIC_API_KEY` is set. The AI answers only from the website text and links to the right page. If the function is not set up or cannot be reached, the assistant falls back to website search.
3. **WhatsApp handoff**: if the website does not cover the question, the assistant says so and offers "Continue on WhatsApp" with the question pre-filled.

To improve an answer, add or edit an entry in `INTENTS`: `keys` are the trigger words or phrases, and `reply` returns the text plus optional follow-up `chips`. Once the Academy confirms details such as its address or office hours, update the matching "ask the office" replies.

### Turning on AI answers (Vercel)

**Grandpa AI** (Liberian AI, pay with Mobile Money):

1. Get a key at https://libgrandpaai.com/get-key.html (or sign in with GitHub on https://libgrandpaai.com/developers.html). Keys start with `gpa_`.
2. In Vercel open the project → **Settings → Environment Variables**, add `GRANDPA_API_KEY` with the key as its value, and save.
3. Redeploy (Deployments → ⋯ → Redeploy). Nothing in the website code needs to change.

Check the key's remaining credit with `curl https://libgrandpaai.com/v1/key -H "Authorization: Bearer gpa_…"` (free). When the credit runs out, the assistant falls back to its built-in answers and WhatsApp until it is topped up.

**Claude** (alternative): add `ANTHROPIC_API_KEY` instead, with a key from https://platform.claude.com. If both keys are set, Grandpa AI is used.

The function only answers requests coming from the website itself. To also allow another address, add an `ALLOWED_ORIGINS` environment variable (comma-separated, e.g. `https://gloriouslifeacademyliberia.org`). To switch AI off, delete the key or set `ACADEMY_AI_ENDPOINT` to `''` in `script.js`. Never put a key in `script.js`, `chatbot.js`, an HTML page or a commit.
