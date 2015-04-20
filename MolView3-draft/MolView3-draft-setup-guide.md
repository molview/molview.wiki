[JSDoc]: http://usejsdoc.org/
[JSDoc3 Bootstrap]: https://github.com/alivedise/jsdoc3-bootstrap
[PCextreme]: https://www.pcextreme.nl/

# Setup guide
This document contains information about the installation details for MolView 3
and is mainly intended for the setup of MolView on the new *molview.org* servers
at [PCextreme].

## Official domains
- `piwik.molview.org` Piwik server for usage analytics
- `static.molview.org` Object storage with S3 compatible API
- `api.molview.org` API server (contains all supported API versions)
- `app.molview.org` Endpoint for the release core
- `beta.molview.org` Endpoint for the beta core
- `docs.molview.org` All (auto-generated) documentation
- `blog.molview.org` Official MolView blog
- `www.molview.org` MolView homepage
- `molview.org` redirected to `www.molview.org`
- `molview.com` redirected to `www.molview.org`

### JSDoc
The [JSDoc3 Bootstrap] template for [JSDoc] will be used to publish documentation,
which is formatted using the JSDoc3 format, on `docs.molview.org`.
