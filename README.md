# WhimCity

Tool for personalized searches of things to do in a city.

Version 1.0.0

WhimCity is a single web page. You describe what you enjoy once. For each search you pick a city and dates, and can add a note for that search only. An AI with web search then finds real events and groups them by theme, or by day if you prefer.

- **My preferences** stay fixed. They only change when you click Edit and save.
- **Anything different this time?** applies to one search only.

## Files

- `index.html`: the app
- `logo.svg`: the whimcity wordmark (the dots on the two i's are orange and teal). The letters are drawn as shapes, so it looks the same without any fonts installed.
- `icon.svg`: the small icon for the browser tab
- `fonts/`: the Public Sans font and its licence, so the page doesn't load anything from Google
- `README.md`: this guide
- `LICENSE.md`: copyright and licence terms

Keep all of these in the same folder.

## What you need

- An API key from **Anthropic** (console.anthropic.com) or **OpenAI** (platform.openai.com). API usage is billed separately from a ChatGPT or Claude chat subscription.
- A modern browser.

## Run it on your computer

1. Download all the files into one folder, then double-click `index.html` to open it in your browser. (Opening it inside a preview, such as the Claude app's file viewer, won't work: previews block the connection to the AI service.)
2. Settings opens the first time (later, use the gear at the top right). Choose the AI service and model, paste your API key, and click **Save**. To use a model that isn't listed, choose **Other** and type its name.
3. Click **Edit** next to "My preferences", describe what you enjoy (and what you avoid), and save.
4. Pick a city and dates. If you like, set a **max cost per person** (0 means free only) and add a note for this search. Then click **Find things to do**. Events whose price isn't listed can still appear, marked "Cost: Unknown".

A search usually takes under two minutes and costs a few cents.

**How thoroughly to search** (in Settings): **Quick** uses up to 5 web searches, **Standard** up to 8, and **Thorough** up to 15, which covers much more but costs about twice as much. The line above the search button shows the current setting.

**Surprise me** (a tick box under the search fields) adds one pick a little outside your preferences, shown under "Something different" with an orange *Surprise* label.

**Not interested** (under each event) removes it from the list. **Find more** won't bring it back, and it's left out of future searches too. You can undo right away, or bring all hidden events back in Settings.

**Recent searches** keeps your last 10 searches. Select one to reopen its results without searching again (and without paying). Use ✕ to remove one.

**Find more** (under the results) searches the same place and dates again, tells the AI what's already listed, and adds only new finds, marked *New*. The main button (**Find things to do**, or **New search** once you have results) starts a fresh search and replaces the list.

## Put it on GitHub Pages

1. Create a repository on GitHub, for example `whimcity`.
2. Upload `index.html`, `logo.svg`, `icon.svg`, `README.md`, `LICENSE.md` and the `fonts` folder (drag the whole folder onto the upload page).
3. In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute it's live at `https://YOUR-USERNAME.github.io/whimcity/`.

## Keep your API key safe

- **Never put an API key in `index.html` or anywhere in the repository.**
- Keys are saved only in your browser's local storage, on your device. On another device, paste the key again.
- Set a monthly spending limit in your Anthropic or OpenAI account.
- This setup is for personal use. To share the app with others, add a small server function (Cloudflare Workers, Netlify or Vercel) that holds the key.

## Things you can change

At the top of the `<script>` section in `index.html`:

| Setting | What it does |
|---|---|
| `PROVIDERS` | The models listed in the Settings drop-down for each AI service. Add a line to list a new model, or use **Other** in Settings. |
| `RESULT_COUNT` | Maximum number of suggestions per search. |
| `DEPTHS` | The Quick, Standard and Thorough search settings: how many web searches Claude may use, and how many candidates the AI gathers before picking the best. |

Colours and fonts are defined at the top of the `<style>` section.

## How it knows where you are

- **Automatically, from your device's time zone.** When the page opens, it reads the time zone (for example `Europe/Berlin`) and fills in the country, plus a city if none is set. Nothing is sent anywhere for this. If you travel to another country and your device's time zone changes, WhimCity switches to the new place and tells you.
- **Use my current location** gives a more precise city. Your browser asks for permission first, then the coordinates are turned into a city name by BigDataCloud's free reverse-geocoding service (no account needed). If you decline, BigDataCloud estimates your city from your internet connection instead.
- You can always type a different city and country yourself.

## Privacy

WhimCity has no server of its own. Your preferences, settings, searches and API key are stored in your browser's local storage, and clearing browser data removes them. The page loads no outside fonts, scripts or trackers. It only connects to the AI service you choose when you search, and to BigDataCloud if you use **Use my current location**.

## Disclaimer

- Results are found by AI and web searches and can be wrong, out of date or cancelled. Check the source page before you go or buy tickets.
- Searches are billed to your own API account. Set a spending limit with Anthropic or OpenAI.
- Your API key is stored in your browser, where browser extensions or anyone using the device could read it. Use a separate key with a low spending limit, and delete it when you stop using WhimCity.
- The code is public in this repository, so you can check what it does with your key.
- Links lead to other websites that WhimCity doesn't control.
- WhimCity is provided as is, without any warranty. Use it at your own risk. See `LICENSE.md`.

## Version

The version number is set by `APP_VERSION` near the top of the `<script>` section in `index.html`, and is shown at the bottom of the page and in Settings. Raise it when you make changes: for example 1.0.1 for a small fix, 1.1.0 for a new feature.

## Copyright and licence

Copyright © 2026 Björn Herrmann.

WhimCity is licensed under the **PolyForm Noncommercial License 1.0.0**. Anyone may use, copy, share and change it for non-commercial purposes, as long as they pass on the licence terms and the copyright notice. Commercial use needs written permission. The full terms, and the third-party fonts and data WhimCity uses, are in `LICENSE.md`.
