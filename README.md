# Pfännchen Ideas 🧀🎄

A small web app for raclette night. Take a photo of your table or type in what you have, and Claude suggests themed pan combinations. Installable on the iPhone Home Screen.

## Files

```
index.html            App (UI, logic, styles)
manifest.webmanifest  Home Screen name and icons
sw.js                 Service worker (offline app shell)
icon.svg              Source icon
apple-touch-icon.png  180×180, iOS Home Screen icon
icon-192.png          Android / PWA icon
icon-512.png          PWA icon
```

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `pfaennchen-ideas`.
2. Upload all files from this folder (or `git push` them).
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the app is live at `https://<your-username>.github.io/pfaennchen-ideas/`.

## Install on iPhone

1. Open the URL in **Safari**.
2. Tap the Share button, then **Add to Home Screen**.
3. Open the app from the Home Screen and tap ⚙︎ to paste your Anthropic API key.

## Notes

- The API key is stored only in the browser on the device (`localStorage`). Calling the API directly from the browser is fine for personal use. Do not publish a page that has your key baked in.
- Choose Claude or Groq in ⚙︎ Settings. Each provider has its own API key. Model IDs are in the `PROVIDERS` block of `index.html`.
- Groq accepts at most 5 images per request; the app batches photos automatically.
- After changing the app, bump `CACHE` in `sw.js` (for example to `pfaennchen-v5`) so phones pick up the new version.
