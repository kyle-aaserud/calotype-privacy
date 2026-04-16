# calotype-privacy

Static GitHub Pages site that hosts Calotype's privacy policy at:

**https://kyleaaserud.github.io/calotype-privacy/**

## Setup (one-time)

1. Create a new public repo on GitHub named `calotype-privacy` under the `kyleaaserud` account.
2. Push the contents of this folder to the `main` branch of that repo.
3. In the repo's **Settings → Pages**, set **Source** to "Deploy from a branch", **Branch** to `main`, and **Folder** to `/ (root)`. Save.
4. Wait ~1 minute, then confirm the URL above loads.

## Studio identity

- Made by: Kyle Aaserud / Solmark
- Contact email in policy: support@solmark.app
- Domain: solmark.app — if you add a CNAME record pointing `privacy.solmark.app` (or similar) to `kyleaaserud.github.io`, add a `CNAME` file here containing the subdomain and update the App Store Connect privacy URL to match. The old github.io URL will still redirect.

## Why this exists

Apple App Review (Guideline 5.1.1) requires a reachable privacy policy URL on the App Store listing. Calotype's policy is short and specific because the app does not collect or transmit any data — see `index.md` for the full text.
