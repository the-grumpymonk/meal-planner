# Meal planner

A meal planning app that installs to a phone's home screen without an app store. It runs entirely in the browser and keeps everything on the device.

- **Plan:** a week of dinners, with any serving size.
- **Recipes:** recipe cards you write, paste from a website, or have AI write. Rate them and keep notes.
- **Cook:** big step-by-step instructions, the ingredients each step needs, tap-to-start timers, and it remembers your place.
- **Mixer:** pick ingredients you have, press Remix, and AI invents a new recipe from them.
- **Shop:** a shopping list built from the week's plan, grouped by aisle. Checked items stay checked when the plan changes.
- **Spices:** a spice rack that tracks how old each jar is, and can add spices from a photo.

The AI features (Create with AI, paste cleanup, Remix and photo scan) use the AI service you choose in Settings. Everything else works with no AI at all.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Name, colors and icons for the home screen |
| `sw.js` | Lets the app open with no internet connection |
| `icons/` | Home screen icons |

There is no build step. Upload the files as they are.

## Put it on GitHub Pages

1. Sign in at [github.com](https://github.com) and create a new repository, for example `meal-planner`.
2. On the repository page, choose **Add file > Upload files**, drag in everything in this folder (keep the `icons` folder), and choose **Commit changes**.
3. Open **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two the page shows your address, like `https://your-name.github.io/meal-planner/`.

On a free GitHub plan, a Pages repository has to be public, so anyone can see the app's code. Your recipes and AI keys are never in the repository; they stay on each phone.

## Add it to a phone's home screen

**iPhone:** open the address in Safari, tap the Share button, then **Add to Home Screen**.

**Android:** open the address in Chrome, tap the menu (three dots), then **Add to Home screen** or **Install app**.

It opens full screen with its own icon. Each phone keeps its own recipes, so two people on two phones each have their own copy. Use **Settings > Backup** to move a copy between phones.

## Turn on the AI features

Open the app, tap the gear at the top, and pick a provider.

| Provider | How to connect | Where |
|---|---|---|
| **OpenRouter** | Tap **Sign in with OpenRouter**. No key to copy. One account reaches Claude, ChatGPT, Gemini and many other models. Add credit on OpenRouter first. | [openrouter.ai](https://openrouter.ai) |
| **Claude (Anthropic)** | Create an API key and paste it in. The default model is Claude Opus 5.6, which needs your organization on standard 30-day data retention. | [platform.claude.com/settings/keys](https://platform.claude.com/settings/keys) |
| **ChatGPT (OpenAI)** | Create an API key and paste it in. | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| **Gemini (Google)** | Create an API key in Google AI Studio and paste it in. | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |

After adding a key, tap **Load models** to pick a model (the app suggests one), then **Test**, then **Save**. For photo scanning, choose a model that can read images.

These are developer accounts, separate from a ChatGPT, Claude or Gemini subscription, and each use is billed to that account. A recipe or a photo scan costs a few cents or less on most models.

OpenRouter is the only one with a real sign-in that works from a page like this. The others don't offer a way to sign in from someone else's web app, which is why they take a key.

### About the keys

- A key is saved only in that phone's browser storage and sent only to the provider you picked. It is never added to the repository.
- Anyone who can use the phone can open Settings and see the key, so only add one on a phone you trust.
- Set a monthly spending limit with the provider, and delete the key there if a phone is lost.

## Backups

Everything is saved on the device. If the browser's website data is cleared, it is gone. Open **Settings > Backup** and choose **Save backup file** now and then. **Restore from file** brings a backup back, on the same phone or a new one, and adds it to what is already there.

## Updating the app

Upload the changed files to the repository again. Phones pick up the new version the next time the app is opened with an internet connection.
