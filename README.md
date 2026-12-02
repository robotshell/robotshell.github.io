# robotshell.github.io

[![Website](https://img.shields.io/website?url=https%3A%2F%2Frobotshell.github.io&label=robotshell.github.io)](https://robotshell.github.io)
[![Built with Jekyll](https://img.shields.io/badge/built%20with-Jekyll-cc0000?logo=jekyll)](https://jekyllrb.com)
[![Hosted on GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-222?logo=github)](https://pages.github.com)

Personal website and portfolio of **Robotshell**: Penetration Tester, Bug Bounty Hunter and Security Researcher with 7+ years of experience in cybersecurity.

**🌐 Live site:** https://robotshell.github.io

![Preview](assets/img/og-image.png)

---

## What's inside

The site is a single, responsive page with the following sections:

| Section | Content |
| --- | --- |
| **About** | Short bio and areas of focus |
| **Experience** | 7+ years in cybersecurity |
| **Bug Bounty** | Activity and stats on Synack Red Team, HackerOne and Open Bug Bounty |
| **Awards** | Synack 15for15 award (Acropolis inductee, class of 2026) and IAAC-CON best speaker awards |
| **Certifications** | CPENT, OSWE, eWPTXv2 and eCPPT, plus other vendor certifications |
| **Tools** | Open-source offensive tools (Konfusio, FileAnalyzer, MagicRecon…) |
| **Talks** | Conferences and talks (Ekoparty, Bitup, IAAC-CON…) |
| **Research** | CVEs, exploits, articles, Nuclei templates and other contributions |

### Features

- Dark, responsive design with no front-end frameworks or build step
- Content driven by YAML files: no HTML editing needed to update it
- SEO-ready: Open Graph/Twitter cards, `Person` JSON-LD structured data, `sitemap.xml` and `robots.txt`
- [`security.txt`](https://robotshell.github.io/.well-known/security.txt) (RFC 9116) with a published PGP key
- Custom terminal-style 404 page
- Accessible: semantic HTML, keyboard navigation, WCAG AA color contrast, `prefers-reduced-motion` support

## Tech stack

- [Jekyll](https://jekyllrb.com) static site generator, deployed automatically by GitHub Pages
- Plain HTML + CSS (no preprocessors) and a few lines of vanilla JavaScript
- [Inter](https://rsms.me/inter/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) fonts
- Inline SVG icons (no icon fonts)

## Project structure

```
.
├── _config.yml           # Site settings: name, bio, tagline, social links, PGP key
├── _data/                # Site content (edit these to update the website)
│   ├── awards.yml
│   ├── bugbounty.yml
│   ├── certifications.yml
│   ├── research.yml
│   ├── talks.yml
│   └── tools.yml
├── _includes/            # One HTML partial per section (hero, about, bugbounty…)
├── _layouts/default.html # Page layout: puts the sections in order
├── assets/
│   ├── css/main.css      # All styles
│   ├── js/main.js        # Mobile menu and sticky header
│   ├── img/              # Images, issuer logos and social preview image
│   └── pgp.asc           # PGP public key
├── .well-known/security.txt
├── 404.html
├── robots.txt
└── sitemap.xml
```

## Updating content

Most changes only require editing a YAML file in `_data/`:

- **New certification:** add an entry to `_data/certifications.yml`. Set `featured: true` to show it as a card (add a `logo:` for the issuer logo); otherwise it goes under *Other certifications*.
- **New talk:** add an entry to `_data/talks.yml` and put its image in `assets/img/`.
- **New tool:** add an entry to `_data/tools.yml`.
- **Bug bounty stats:** update `_data/bugbounty.yml`. The total shown on the home page is calculated automatically from the `reported` values.
- **Bio, tagline, contact details:** edit `_config.yml`.

## Running locally

Requires Ruby and Jekyll:

```bash
gem install jekyll
jekyll serve
```

Then open http://localhost:4000. Pushing to `main` publishes the site through GitHub Pages.

## Contact

- Email: robotshelld@protonmail.com ([PGP key](https://robotshell.github.io/assets/pgp.asc), fingerprint `0160 D5A2 1395 D474 B532 1BDF 1F87 39BF A7EB 4A67`)
- GitHub: [@robotshell](https://github.com/robotshell)
- X: [@robotshelld](https://x.com/robotshelld)
- HackerOne: [robotshelld](https://hackerone.com/robotshelld)
- Synack Acropolis: [robotshell](https://acropolis.synack.com/inductees/robotshell)
- Open Bug Bounty: [Robotshell](https://www.openbugbounty.org/researchers/Robotshell/)

## License

Released under the [MIT License](LICENSE.txt) © 2026 Robotshell.
