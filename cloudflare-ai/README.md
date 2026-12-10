# ABISHOP AI Mockup — Cloudflare Worker

This deployable package serves the ABISHOP site and securely proxies mockup requests to OpenAI. The API key stays in Cloudflare and is never exposed in the browser.

## Deploy

1. Create an OpenAI API key with image generation access and enable API billing. Do not paste the key into HTML or chat.
2. In a terminal, run `npx wrangler login`.
3. From this folder, add the encrypted server secret: `npx wrangler secret put OPENAI_API_KEY`.
4. Deploy with `npx wrangler deploy`.
5. Open the generated `*.workers.dev` address. The app calls `/api/mockup` on the same host.

Each selected garment triggers one image edit request using `gpt-image-2.6-flare` at high quality, 1024 × 1024 PNG. Each request may incur API charges on the connected OpenAI account. The included in-memory rate limit is only a prototype safeguard; add Cloudflare persistent rate limiting before a public launch.

The `public/` directory contains the landing page, admin prototype, and static assets. `src/index.js` validates uploads/options and calls the Images edits API.


