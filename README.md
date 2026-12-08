# euPDF landing page

Static enterprise-first homepage, visually connected to Job Done Marketing LLC for [eupdf.com](https://eupdf.com/), intended for GitHub Pages.

## Files

- `index.html` — homepage content and lightweight mobile-navigation script
- `assets/site.css` — responsive visual design
- `assets/favicon.svg` — site icon
- `CNAME` — GitHub Pages custom domain (`eupdf.com`)
- `robots.txt`, `sitemap.xml` — basic indexing files

## Publish with GitHub Pages

1. Create a new GitHub repository for the landing page.
2. Upload the contents of this folder to the repository root (not the enclosing folder).
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`.
4. In **Settings → Pages → Custom domain**, set `eupdf.com`. The `CNAME` file is already included.
5. At the DNS provider for `eupdf.com`, configure the apex records to GitHub Pages' current published A/AAAA values and configure `www` as a CNAME to the GitHub Pages hostname shown in GitHub's documentation. Remove conflicting records. Follow GitHub's current instructions rather than relying on old cached IP values.
6. Wait for DNS validation, then enable **Enforce HTTPS** in the Pages settings.

## Existing applications

This repository contains only the new static homepage. It does not include, modify, proxy or migrate either existing Webdock application.

The homepage links to:

- `https://free.eupdf.com/`
- `https://dashboard.eupdf.com/`

Configure those hostnames in DNS to point to the existing Webdock server(s), then add the hostnames to the existing web-server virtual-host/TLS configuration as required. Keep application code, databases, payment flows, APIs and processing services unchanged. Test each hostname and its existing integrations before changing public links.

## Contact

Enterprise enquiries are directed to `sales@eupdf.com`.

## Brand relationship

The homepage identifies euPDF as a Job Done Marketing LLC product and links to [jobdone.marketing](https://jobdone.marketing/). The existing euPDF services remain independently hosted on Webdock.
