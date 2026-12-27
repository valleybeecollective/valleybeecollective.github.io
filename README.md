# Valley Bee Collective website

A [Jekyll](https://jekyllrb.com) site for free hosting on
[GitHub Pages](https://pages.github.com), organized like the
[Frederick bees site](https://github.com/frederickbees/frederickbees.github.io):
content lives in plain text files, apart from the styling.

## Change something

On GitHub, open the file, click the pencil, edit, then click **Commit changes**.
The live site rebuilds itself in a minute or two.

| To change | Edit |
|---|---|
| Jar and bulk sizes | `_data/honey.yml` |
| Spring, summer and fall forage | `_data/forage.yml` |
| Queens and nucs | `_data/bees.yml` |
| Headline, email, phone | `_config.yml` |
| Top menu | `_data/nav.yml` |
| Your story, beeswax and contact wording | `valley.html`, `beeswax.html` and `contact.html` in `_includes/` |
| Paintings | `assets/img/` (same names as the Drive Website folder, without "-v2") |
| Colors and fonts | `_sass/_tokens.scss` |

**Add a page:** create `pages/my-page.md` starting with

    ---
    title: My page
    ---

then add it to `_data/nav.yml`.

## Put it online the first time

1. On GitHub, create an organization or use your own account.
2. Create a **public** repository named `ACCOUNT.github.io`, where ACCOUNT is
   that organization or account name.
3. Upload everything in this folder, including the hidden `.github` folder.
4. In the repository, open **Settings > Pages** and set **Source** to
   **GitHub Actions**.
5. Open the **Actions** tab and wait for the green check. The site is at
   `https://ACCOUNT.github.io`.

If you use a different repository name, set `baseurl: "/that-name"` in
`_config.yml`.

## Connect valleybeecollective.com

Do this after you have bought the domain and the site works on `github.io`.

1. On GitHub, open **Settings > Pages**. Under **Custom domain** enter
   `www.valleybeecollective.com` and save.
2. Where you bought the domain, open its DNS settings and add:

   | Type | Name | Value |
   |---|---|---|
   | CNAME | `www` | `ACCOUNT.github.io` |
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |

   Remove any "parked page" records already there for `www` or `@`.
3. Back in **Settings > Pages**, wait for the DNS check to pass, then tick
   **Enforce HTTPS**. This can take up to a day.

Both valleybeecollective.com and www.valleybeecollective.com will then open
the site.

## How people reach you

There is no order form and no prices. Each button opens an email to the address
in `_config.yml`. The phone number is in that file too.

## Preview on your own computer

    bundle install
    bundle exec jekyll serve

Fonts are Grenze and Barlow, both under the SIL Open Font License
(`assets/fonts`).
