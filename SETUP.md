# Xgo App — Easy Setup Guide

## Run the app

1. Unzip `garland-app.zip`.
2. Open `app.html` in your web browser (Chrome, Edge, Firefox or Safari).
3. No install, no account, no internet needed.

## Set up a product (3 steps)

1. **Pick** — search or browse the 22 products on the home screen, and click "Set up this one".
2. **Download** — open the zip for that product (bought separately) and unzip it.
3. **Follow** — open the README in that product's zip and follow it, one step at a time.

## Set up the chatbots

- **Stream Chatbot (Twitch / YouTube / Kick):** open its README, try `python3 chatbot.py --demo` first, then follow `TWITCH_SETUP.md` for Twitch.
- **YouTube Chatbot:** follow its README and `youtube_setup.py --dry-run` first.
- **Kick Chatbot:** follow its README and `kick_setup.py --dry-run` first.
- **Discord Chatbot:** follow its README and `discord_setup.py --dry-run` first.
- **Bot Control in this app:** press "Start bot", pick a platform, type a test message, and watch the demo reply. It is not connected to real chat.

## Set up Music and Video

- **Xgo Music:** open `player.html` in your browser. No account needed.
- **Xgo Video:** open `video.html` in your browser. No account needed.

## Set up Easy Assistant and Blind Gamer Companion

- Open `easy.html` or `companion.html` in your browser.
- Large text, big buttons, voice read-aloud if your browser supports it.
- No account, no personal data needed.

## Social media setup (real connection)

- **Twitch:** create a Twitch account, get an OAuth token from twitchapps.com/tmi, set it as an environment variable, never share it.
- **YouTube:** create a channel, get an API key, never share it.
- **Kick:** create an account, get an API key, never share it.
- **Discord:** create a server and a bot, get a bot token, never share it.
- Test in your own channel / server first, with a moderator watching.

## If you get stuck

- Read the README in the product zip again, slowly, one step at a time.
- Ask a trusted person to help.
- Do not share passwords, API keys or tokens with anyone.
