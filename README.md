<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="Cloud Native Campfire" width="640">
  </picture>
</p>

<p align="center"><strong>Where Innovators Gather™</strong></p>

## Put the site online

1. Upload everything in this folder to a public GitHub repository, keeping `assets` as a folder.
2. Open **Settings → Pages**. Choose **Deploy from a branch**, then `main` and `/ (root)`. Save.
3. On the same page, enter `cloudnativecampfire.com` under **Custom domain** and save.
4. Where the domain was bought, add the DNS records below.
5. When GitHub's DNS check passes, tick **Enforce HTTPS**.

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | YOUR-GITHUB-NAME.github.io |

## Make it yours

Everything is in `index.html`. There is nothing to install or build.

- **Links:** find `YOUR LINKS` and paste your addresses. Empty links stay hidden.
- **Tagline:** edit the `<p>` under the logo, and the two description lines near the top.
- **Link preview:** replace `assets/share.png` to change the picture shown on LinkedIn and Slack.

Montserrat is used under the SIL Open Font License.
