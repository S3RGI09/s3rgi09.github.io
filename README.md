# S3RGI09 — Personal Portfolio

The source repository for [s3rgi09.github.io](https://s3rgi09.github.io/), a personal portfolio documenting my interests, technical work and independent projects across software development, systems engineering and cybersecurity.

## Overview

The site is a lightweight, static portfolio built with standard web technologies and published through GitHub Pages.

It includes:

- A personal introduction and technical areas of interest.
- A curated selection of software and infrastructure projects.
- Project detail pages.
- English and Spanish language content.
- Contact and résumé links.

## Technology

- HTML
- CSS
- JavaScript
- GitHub Pages

The site does not require a frontend framework or a build step for its current static pages.

## Repository structure

The repository contains the main landing page and individual project pages, including:

| File | Description |
| --- | --- |
| `index.html` | Main portfolio page |
| `obscura.html` | Obscura project page |
| `lab.html` | LAB Dashboard project page |
| `fixermac.html` | FixerMac project page |
| `proxyflow.html` | ProxyFlow project page |
| `cyberforecast.html` | CyberForecast project page |
| `404.html` | Custom not-found page |
| `sitemap.xml` | Sitemap for search engines |
| `robots.txt` | Crawler directives |

Additional pages and static assets may be added as the portfolio evolves.

## Local preview

Clone the repository:

```bash
git clone https://github.com/S3RGI09/s3rgi09.github.io.git
cd s3rgi09.github.io
```

Open `index.html` in a browser, or start a simple local HTTP server with Python:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Deployment

The site is published with GitHub Pages from this repository. Changes pushed to the configured publishing branch are deployed by GitHub Pages.

Live site: **[https://s3rgi09.github.io/](https://s3rgi09.github.io/)**

## Development notes

- Keep the site static and lightweight unless a feature genuinely requires additional infrastructure.
- Check both language versions when editing translated content.
- Test navigation, responsive layouts and local links before publishing.
- Do not commit private credentials, API keys or personal information.

## Contact

For project discussions or technical questions, use the contact details published on the portfolio.

## License

See [LICENSE](LICENSE).
