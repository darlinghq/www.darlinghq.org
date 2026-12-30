This repository contains the sources for www.darlinghq.org.

The website is based on [Hugo](https://gohugo.io/).

## Deployment

Every push to `master` is built with Hugo and published to GitHub Pages by
`.github/workflows/pages.yml`. The Hugo version is pinned there (`HUGO_VERSION`);
build locally with the same version to preview changes:

    hugo server
