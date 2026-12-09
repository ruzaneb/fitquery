# FiQuery v2 — conversational clothing finder
A non-commercial prototype for GitHub Pages. No build step, dependencies or database for the frontend. Live search needs a separate Cloudflare Worker with OpenAI API access. Optional Google Cloud Vision adds reverse-image evidence; without it the system uses AI visual recognition and text-based web search. Neither guarantees an exact match.

## 1. Preview for free
Extract this ZIP, open `index.html`, click **Try an example conversation**. The example is clearly marked and does not contain live listings. For local testing, from this directory run `python3 -m http.server 8000` and visit http://localhost:8000. Upload JPEG/PNG/WebP; images are resized and re-encoded on-device. Without a configured backend, no image is sent and live search is disabled.

## 2. Publish the frontend on GitHub Pages
1. Create a public repository (e.g. `fiquery`) on GitHub.
2. Upload the contents of this folder, including `.nojekyll`, `backend`, and `.gitignore`, not the enclosing folder. Never upload keys or secrets.
3. Go to Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Open `https://YOUR-GITHUB-USERNAME.github.io/fiquery/`.
5. Use GitHub Pages only for a non-commercial test/demo. GitHub Pages prohibits hosting commercial SaaS or online businesses. Keep GitHub as source control and move the public frontend to an appropriate commercial host (e.g. Cloudflare Workers static assets) before launch.

## 3. Connect real AI
Requirements: an OpenAI API account with API billing enabled (separate from ChatGPT subscription), access to the configured model and web search tool, Cloudflare account, Node.js/npm. API calls cost money. Set a low project budget/alerts, and do not share the beta access code publicly. Budget alerts are not hard spending limits. Cloudflare plan limits also apply.

1. Get a project API key from https://platform.openai.com/api-keys and set up API billing. Do not paste the API key into the website or GitHub.
2. In Terminal, `cd` into the extracted `fiquery/backend` folder. Edit `wrangler.toml`: replace `YOUR-GITHUB-USERNAME` with your GitHub username. The allowed origin is only the protocol and host, not `/fiquery/`. Add any alternate preview domain if needed. The default model is `gpt-5-mini`; change it only to a model supporting both image input and web search, and adjust reasoning options if required.
3. Run `npx wrangler login` then `npx wrangler deploy`. Follow Cloudflare prompts. Copy the HTTPS Worker URL.
4. Run `npx wrangler secret put OPENAI_API_KEY` and paste your key when prompted. Run `npx wrangler secret put BETA_ACCESS_CODE` and enter a long random password (e.g. generate locally using `openssl rand -hex 24`). These secrets stay server-side. Requests require this access code, not your OpenAI key.
5. In the website, open Settings. Enter the Worker URL and the beta access code, save. Settings are kept in memory and reset on reload. Optionally edit `config.js` with the Worker URL (not any secret) and push to GitHub so you don't need to enter the URL again.
6. Upload a clothing photo and send (an empty message with a photo defaults to identification + listing search). Ask follow-ups such as “Only show used size medium under $40” or “Find sold listings for this colorway.”

## 4. Optional: actual reverse-image lookup
The OpenAI search tool searches the web using text; it is not a reverse-image index. For additional visual matching, create a Google Cloud project, enable Cloud Vision API and billing, generate an API key restricted to Cloud Vision API, and run `npx wrangler secret put GOOGLE_VISION_KEY` in `backend`. This invokes WEB_DETECTION and LOGO_DETECTION on a new image; matching pages and entities become candidate clues for the AI to verify by web search. Calls may be billed. Failed/absent Vision lookup falls back to AI vision + text search. See https://cloud.google.com/vision/docs/detecting-web.

## 5. Test checklist
- Preview mode clearly says example; real uploads cannot produce fake results without credentials.
- Upload a known garment with legible brand and model tag; compare identification and each cited link manually. Try an unbranded item, a screenshot with multiple garments, a close-up of a tag, and a vintage item with no current stock.
- Check new retail, secondhand and past listings separately; follow-ups should retain the image and recent messages.
- Test wrong access code, invalid file, unreachable backend and provider rate limits.
- Run mocked backend tests: from project root `node --test tests/worker.test.mjs` (Node 20+). Mock tests verify API request shape, CORS, authorization, citations and error handling, not accuracy or live provider access.

## Scope and privacy
Photos and recent chat history are held in the browser tab, not a FiQuery database. Live requests transmit the photo/history to the Worker and OpenAI; if enabled Google Vision receives new photos too. OpenAI request storage is disabled (`store:false`), but provider retention/monitoring policies still apply. No guarantee of private or zero-retention processing. Don't upload sensitive personal images. No automatic retailer feed, inventory verification, scraping private sites, affiliation, or checkout. Public indexed results are incomplete; some marketplaces block search engines, and sold listings may disappear. Prices and availability can change. The chat uses provider citations rather than fabricated links. The shared beta code is appropriate only for a small controlled test; before public launch add per-user authentication, server-side rate limits, abuse protection, privacy policy and monitoring. No persistent user accounts/history or payment integration.

Official docs: https://developers.openai.com/api/docs/guides/tools-web-search ; https://developers.openai.com/api/docs/guides/images-vision ; https://developers.cloudflare.com/workers/configuration/secrets/ ; https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
