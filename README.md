# Kesslo legal pages

Privacy policy and terms of use for Kesslo, served by GitHub Pages.

- Privacy policy: https://crypt1cmirag3.github.io/kesslo-legal/privacy.html
- Terms of use: https://crypt1cmirag3.github.io/kesslo-legal/terms.html
- Account deletion (for Play): https://crypt1cmirag3.github.io/kesslo-legal/privacy.html#delete-account

Contact: contact@kesslo.app

## Updating

1. Edit the policy text and rebuild `index.html`, `privacy.html` and `terms.html`.
2. Commit and push to `main`. GitHub Pages republishes the site in about a minute.

Pages settings: Settings > Pages > Deploy from a branch > `main` / root.

## Website (kesslo.app home page)

`index.html`, `assets/`, `favicon*`, `robots.txt` are the built marketing site from `C:\Users\nikhi\Projects\kesslo-website`.
To update: in that folder run `npm run build:pages`, then copy `dist/client/*` here (keep `privacy.html`, `terms.html`, `app-ads.txt`, `CNAME`), commit and push.
Launch sign-ups go to the `launch_signups` table in the Kesslo Supabase project.
