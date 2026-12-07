# keystone-site

The marketing site for keystone1b.com. One static page plus privacy and terms.

## Files

- `index.html` — the site
- `privacy/index.html` — served at /privacy
- `terms/index.html` — served at /terms
- `CNAME` — tells GitHub Pages the custom domain is keystone1b.com

## Publishing

1. This repo must be **public** for GitHub Pages on a free account.
   Settings -> General -> Danger Zone -> Change visibility -> Public.
2. Settings -> Pages -> Source: Deploy from a branch, branch `main`, folder `/ (root)`.
3. The CNAME file sets the custom domain automatically. Confirm keystone1b.com
   appears under Settings -> Pages -> Custom domain.
4. In Wix DNS, delete the old Base44 A and CNAME records, then add:

   | Type  | Host | Value                   |
   | ----- | ---- | ----------------------- |
   | A     | @    | 185.199.108.153         |
   | A     | @    | 185.199.109.153         |
   | A     | @    | 185.199.110.153         |
   | A     | @    | 185.199.111.153         |
   | CNAME | www  | keystone01mr.github.io  |

   Leave every MX and TXT record alone. Those are the branded mailboxes.
5. Once the site loads over HTTPS, tick Settings -> Pages -> Enforce HTTPS.

## Editing

It is plain HTML with the CSS inline, no build step. Edit the file, commit,
and GitHub Pages republishes within a minute.
