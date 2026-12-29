# Hosting

Where the site is served from, its DNS and email records, and how Tern's pages get here.

## GitHub Pages and DNS

- **GitHub Pages:** repository `a-thread/purlieus`, branch `main`, folder
  `/`, custom domain `purlieus.dev` (verified for the `a-thread` account),
  HTTPS enforced. `.dev` only works over HTTPS.
- **DNS is at GoDaddy.** The website records are:
  - `A` on `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
    `185.199.111.153`
  - `AAAA` on `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`,
    `2606:50c0:8002::153`, `2606:50c0:8003::153`
  - `CNAME` `www` → `a-thread.github.io`
  - `TXT` `_github-pages-challenge-a-thread`: GitHub's domain verification
- **Email** (`admin@purlieus.dev`) is Microsoft 365 through GoDaddy. Its
  records (`MX`, `autodiscover`, the `_domainkey` DKIM CNAMEs, `msoid`, SPF and
  the Microsoft `TXT` on `@`, `_dmarc`, and the Lync/SIP records) must stay as
  they are.

## Tern's pages

`tern/` is a copy of the web pages in the Tern repository's `docs/` folder:
everything there except Markdown files. Edit the pages there, not here; the next
sync overwrites anything changed in `tern/`.

The [Sync Tern pages](../.github/workflows/sync-tern.yml) workflow replaces
`tern/` from Tern's `main` every hour, commits only when something changed, and
then asks Pages to deploy. It needs no secrets, because Tern is public. To sync
at once, run it from the Actions tab or:

```powershell
gh workflow run sync-tern.yml --repo a-thread/purlieus
```

- GitHub can start scheduled runs late, and turns the schedule off after 60 days
  without activity in this repository. It emails first; turn it back on from the
  Actions tab.
- If Tern's repository becomes private, the workflow will need a token that can
  read it.
- The workflow stops without touching `tern/` if one of the main pages is
  missing from the source. If a page moves, update the list in the workflow.

This repository must not be named `a-thread.github.io`. Under that name the
domain also applies to every other project site on the account.

Tern's own GitHub Pages serves the originals at
`https://a-thread.github.io/tern/`, without styles, because the pages ask for
this site's `/styles.css`. Installed copies of the app and the store listings use
`https://purlieus.dev/tern/...`.
