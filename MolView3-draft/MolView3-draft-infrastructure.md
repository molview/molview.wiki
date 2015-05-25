[sphinx]: http://sphinx-doc.org/
[readthedocs]: https://readthedocs.org/
[pcextreme]: https://www.pcextreme.nl/

# Infrastructure
This document contains information about the infrastructure of MolView 3.
MolView 3 will be hosted on the servers provided by [PCextreme].
Below is an overview of all domains included in this infrastructure.

| Domain                  | Purpose
|-------------------------|-----------------------------------------------------
| `molview.org`           | Redirect to `www.molview.org`
| `molview.com`           | Redirect to `www.molview.org`
| `molview.net`           | Redirect to `www.molview.org`
| `www.molview.org`       | Landing page
| `static.molview.org`    | Object storage
| `*.ws.molview.org`      | Web-services endpoint
| `*.app.molview.org`     | Web-applications endpoint
| `blog.molview.org`      | CNAME for blog at GitHub Pages
| `docs.molview.org`      | CNAME for documentation at ReadTheDocs
| `analytics.molview.org` | Piwik server for web analytics

## CloudFlare

## Cloudify
### Installation
### Deployment
### Versioning
### Caching

## Object storage
### Updating data
### Versioning

## Development environment
### Vagrant

## Documentation
All documentation is managed per repository using [Sphinx]. The MolView Core
repository contains all general documentation. This repository is also published
as parent project at [ReadTheDocs], all other repositories will be published as
subprojects under this parent project. The official CNAME for the documentation
at ReadTheDocs is `docs.molview.org`. Details about documentation style are
included in the [[Style guide|MolView3-draft-style-guide]].
