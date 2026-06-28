# wallpaper-orchestrator-site

Marketing and policy site for the
[Wallpaper Orchestrator](https://github.com/egorlintos-spec/wallpaper-orchestrator)
desktop application. Hosted on Vercel as a static site, no build step.

## Pages

| Path             | Purpose                                                       |
|------------------|---------------------------------------------------------------|
| `/`              | Landing page (features, how it works, FAQ).                   |
| `/privacy.html`  | Privacy Policy. Required by Pinterest API review.             |
| `/terms.html`    | Terms of Service.                                             |
| `/contact.html`  | Contact email and links.                                      |

## Local preview

No build needed. Open `index.html` in a browser, or run any static server:

```bash
npx serve .
# or
python -m http.server 8080
```

## Deploy

The repo is connected to Vercel. Every push to `main` triggers a production deploy.

To deploy manually with the [Vercel CLI](https://vercel.com/docs/cli):

```bash
npm i -g vercel
vercel --prod
```

## Before submitting to Pinterest

1. Replace the contact email in `contact.html` with a real address.
2. Update the "Last updated" dates in `privacy.html` and `terms.html` if you edit them.
3. Verify that `https://<your-domain>/privacy.html` is reachable — Pinterest will check it.

## License

The site content is released under the MIT license (same as the application).
