# My Word public website (GitHub Pages)

Static site for **https://myword-app.com/**.

| Path | File |
| --- | --- |
| `/` | `index.html` |
| `/privacy` | `privacy/index.html` |
| `/terms` | `terms/index.html` |
| `/delete-account` | `delete-account/index.html` |
| `/invite/[token]` | `invite/index.html` via the `404.html` path fallback |
| `/.well-known/assetlinks.json` | Android App Links association for `app.myword.mobile` |
| `/.well-known/apple-app-site-association` | Future iOS Universal Links association |

This folder is separate from the Expo app build. It does not contain API keys or `.env` values.

**Status:** Published from `main` through GitHub Pages. The invitation route uses a custom
404 fallback because GitHub Pages is static and does not natively support dynamic path
segments. Android App Links use the Google Play App Signing certificate association.

## Preview locally

From this directory:

```bash
cd website
python3 -m http.server 5500
```

Open:

- http://127.0.0.1:5500/
- http://127.0.0.1:5500/privacy/
- http://127.0.0.1:5500/terms/
- http://127.0.0.1:5500/delete-account/
- http://127.0.0.1:5500/invite/?t=demoinvite01token

These pages are plain HTML. No sign-in is required.

## Existing GitHub Pages setup

1. Repository: `cbooker100184/myword-app-website`.
2. Pages source: `main`, `/ (root)`.
3. Custom domain: `myword-app.com` (recorded in `CNAME`).
4. Do **not** upload `.env`, app secrets or private invitation data.

Recommended custom domain in GitHub Pages settings: `myword-app.com` (apex). With the DNS below, `www.myword-app.com` will redirect to the apex (or the reverse, depending which you set as the primary custom domain).

## DNS at 123-reg

Values below match [GitHub’s current Pages custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) (A / AAAA for apex; CNAME for `www`).

The live `www` CNAME target is `cbooker100184.github.io` without a repository-name suffix.

### Apex `myword-app.com`

| Type | Host / name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

### `www.myword-app.com`

| Type | Host / name | Value |
| --- | --- | --- |
| CNAME | `www` | `cbooker100184.github.io` |

Remove conflicting default A/CNAME records 123-reg may have created for `@` or `www`. Do not use a wildcard `*.myword-app.com` record.

DNS can take up to 24 hours. Then enable **Enforce HTTPS** in GitHub Pages settings.

## Confirm before public launch

- Registered office address (and UK registration part if required on the site)
- Privacy Policy effective / adoption date
- ICO data protection fee / registration status
- Lawful bases and retention periods (including anonymised financial archive)
- Legal review of Privacy Policy wording
- How 18+ will be enforced at sign-up
- Exact GitHub username/org for the `www` CNAME target
