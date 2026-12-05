# Gymfito Developer Website

Static GitHub Pages website for Gymfito.

## Files

- `index.html` — responsive app landing page.
- `app-ads.txt` — AdMob authorized seller declaration. It must stay at the domain root:
  `https://kasemsamra.github.io/app-ads.txt`
- `.nojekyll` — disables Jekyll processing for static assets.

## Enable GitHub Pages

In the repository settings:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**.
4. Save.

The website should publish at:

https://kasemsamra.github.io/

## AdMob verification

After GitHub Pages finishes deploying, open:

https://kasemsamra.github.io/app-ads.txt

Confirm that the page displays exactly the authorized seller line. Then in AdMob, run **Check for updates** in the app verification flow.

In App Store Connect, set the app's **Marketing URL** to:

https://kasemsamra.github.io/

Keep the existing Privacy Policy and Support URLs unchanged.

## Important

Do not move `app-ads.txt` into a subfolder. Google checks it at the root of the developer website domain.
