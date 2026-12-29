# PlateMask Support

Public static privacy policy and support pages for PlateMask (iOS), in Simplified Chinese and English.

- `index.html`: landing page
- `privacy.html`: privacy policy
- `support.html`: support and frequently asked questions

Open `index.html` in a browser to preview the pages locally. The pages use inline CSS and have no external dependencies or tracking scripts.

## Connect to Cloudflare Pages

1. In the Cloudflare dashboard, go to **Workers & Pages** and create a **Pages** project connected to Git.
2. Select `s1-team/PlateMask-support`.
3. Use these settings:
   - Production branch: `main`
   - Root directory: leave as the repository root (`/`)
   - Framework preset: **None**
   - Build command: leave empty
   - Build output directory: `/`
4. Save and deploy. Cloudflare will provide an HTTPS URL ending in `pages.dev`. Future pushes to `main` deploy automatically.
5. In App Store Connect, use the deployed `/privacy.html` URL as the Privacy Policy URL and `/support.html` as the Support URL.

To connect a custom domain later, open the Pages project and add it under **Custom domains**.

## Alternative: GitHub Pages

In the repository's **Settings → Pages**, deploy from the `main` branch and the `/(root)` folder.

## Adding a support email

Support currently goes through [GitHub Issues](https://github.com/s1-team/PlateMask-support/issues). Keep Issues enabled in the repository settings.

If you later want to publish a dedicated support email address, add a `mailto:` link to both contact blocks in `support.html`, at the comments marked `Optional dedicated support email`. You can also add it to both Contact sections in `privacy.html`. Use an address intended for public support, then commit and push the change.
