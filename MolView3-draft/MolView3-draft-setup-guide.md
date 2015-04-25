[PCextreme]: https://www.pcextreme.nl/
[JSDoc]: http://usejsdoc.org/
[JSDoc3 Bootstrap]: https://github.com/alivedise/jsdoc3-bootstrap

# Setup guide
This document contains information about the installation details for MolView 3
and is mainly intended for the setup of MolView on the new *molview.org* servers
at [PCextreme].

## Official domains
- `www.molview.org` MolView landing page
- `analytics.molview.org` Piwik server for usage analytics
- `static.molview.org` Object storage with S3 compatible API
- `*.ws.molview.org` Primary web-services endpoint running Dokku
- `*.app.molview.org` Primary application server endpoint running Dokku
- `docs.molview.org` All (auto-generated) documentation from GitHub Pages
- `blog.molview.org` Official MolView blog from GitHub Pages
- `molview.org` redirected to `www.molview.org`
- `molview.com` redirected to `www.molview.org`

### JSDoc
The [JSDoc3 Bootstrap] template for [JSDoc] will be used to publish documentation,
which is formatted using the JSDoc3 format, on `docs.molview.org`.
