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

`tern/` is a copy of the web pages in the Tern repository's `docs/` folder. Edit
them there, then copy them here; this site does not update on its own.

This repository must not be named `a-thread.github.io`. Under that name the
domain also applies to every other project site on the account.

Tern's own GitHub Pages serves the originals at
`https://a-thread.github.io/tern/`. Installed copies of the app and the store
listings use `https://purlieus.dev/tern/...`.
