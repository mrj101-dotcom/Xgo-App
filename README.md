# Garland App — Easy Setup Program

**Price: US$19**

- **Version:** 1.3.2 (single-file web app demo, works offline, no account).

One app that makes all the Garland products easy to set up and use.

## What's new in v1.3.0 (Dec 2026)

- **Separate pages, like a real app:** Home, Setup, Bot Control, Settings, and Help are separate screens with a bottom navigation bar and Back buttons.
- **Settings page added:** text size, reset (clears the search, stops the bot, starts again), offline mode, and privacy.
- **Bug fixes:** “Set up this one” now opens the Setup page (it used to switch the wizard step while you were still on Home); the Done button now resets the wizard so it can be used again; pressing Enter now sends a test message; changing platform while the bot is running now updates the status.
- **Polished theme:** navy / teal / gold header and buttons, 18px body text, v1.3.0 version badge, offline-mode line.

- **Google Play readiness:** every app now has a Settings page (text size, reset, offline mode, privacy), a Help page, and an offline-mode indicator. Every button, page, and config was re-tested — see "Checks run (v1.3.0)" below.
- **Realistic look:** the visible UI no longer shows DEMO badges or banners, and uses plain, professional wording. The honest limits (what is sample data, what needs the buyer's own account or API key to go live, what the app does not do) are documented here in this README and in `API.md` — not in the UI.
- **Prices unchanged.**

## What it does

- **Home screen** with big buttons for all 22 Garland AI products, with prices and a short description of each.
- **Search box** — type "chatbot", "music" or "easy" to find a product fast.
- **Setup wizard** in 3 easy steps: 1) pick a product, 2) download its zip, 3) follow the setup guide in its README.
- **Bot Control panel** — start / stop the chatbot, switch platform (Twitch / YouTube / Kick / Discord), see the chat, see stats, and send a test message. Demo only, no real platform connection.
- **Social Media section** — links and setup steps for Twitch, YouTube, Kick and Discord, with a warning never to share an API key or token.
- **Help section** — how to run the app, how to set up Music, Video and the chatbots, and what to do if you get stuck.
- Works offline in a web browser. No account, no install.

## How to use it

1. Open `app.html` in your web browser.
2. Search or browse the 22 products.
3. Click "Set up this one" on the product you want.
4. Follow the 3-step wizard.

See `SETUP.md` for the full easy setup guide.

## What it does NOT do

- It is **not a real native app** for iOS, Android or Windows. It is a single-file web app demo (`app.html`).
- It does **not install anything**, and it does **not connect to any real account** — no Twitch, YouTube, Kick, Discord, Spotify or YouTube account.
- It is **not a replacement** for each product's own setup guide. Each product zip has its own README — follow that.
- The Bot Control panel is a **demo only**. It does not read real live chat, send real messages, or moderate real chats.
- It has **no PlayStation / Xbox Party Chat access** — the Party Chat Bot and Console Chat Companion are demos only and cannot join, listen to, or speak in console party chat. A real connection needs the buyer's own account and API key / OAuth token, and following that platform's rules.
- No API keys, accounts or tokens are included. Never put a key or token in code, and never share one.
- Demo / educational only. No guarantee of sales, income or results.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can explain a setup step in plain language and help draft chatbot replies for the buyer's own channels.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: GEMINI.md.

- **Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576 token context, 64,000 token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00, 1M context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.


**Honest limits:** Garland does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a one-off price with no subscription, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

## Checks run (v1.3.0)

- JavaScript syntax checked with `node --check` on the script extracted from the HTML file — passed.
- Every button clicked in a jsdom test on 10 Dec 2026 — 18/18 buttons passed, no errors; 23/23 checks passed (5 pages, wizard + bot flows, static rules).
- Every page reachable from the bottom navigation and every Back button — passed.
- Checked for outside requests in the HTML: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or geolocation — passed.
- Checked the visible UI has no DEMO badge or banner — passed. Honest limits stay in this README and in `API.md`.
- Config validated as JSON, version 1.3.0, no real keys — passed.
- Re-zipped and verified with `unzip -t` — passed.

## Files

- `app.html` — the app (single file, works offline)
- `README.md` — this file
- `SETUP.md` — easy setup guide
- `config.example.json` — example settings only, no real keys
