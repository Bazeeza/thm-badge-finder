# Local badge images (optional fallback)

[![Français](https://img.shields.io/badge/Langue-Français-3fe0a0?style=for-the-badge)](README.fr.md)
[![English](https://img.shields.io/badge/Language-English-2b9dff?style=for-the-badge)](README.md)

The site loads official artwork from `https://assets.tryhackme.com/img/badges/<img>` using the `img` field in `data/badges.js`. A file here named `<slug>.png` is used only when that CDN image fails to load. Badges with no known CDN file show their initials until their `img` is found. Badges that currently have no known CDN file:

mac-sleuth, filesystem-sleuth, memory-sleuth, linux-sleuth, windows-sleuth, malbuster, flow-hunter, apt-x-hunter, m365-sentry, domain-guardian, tooling-specialist, soc-level-up, league-locked-legend, study-group, best-friends-forever, trytrailme, alpha, beta, monthly-hacker, 1750-day-streak, 2000-day-streak

```mermaid
flowchart LR
    IMG["img field<br/>in data/badges.js"] --> CDN{"TryHackMe CDN image<br/>loads?"}
    CDN -->|"Yes"| SHOW["Official artwork"]
    CDN -->|"No"| LOCAL{"assets/badges/slug.png<br/>loads?"}
    LOCAL -->|"Yes"| SHOWL["Local image"]
    LOCAL -->|"No"| INIT["Badge initials"]
    IMG -.->|"no known CDN file"| INIT
```

Artwork belongs to TryHackMe; remove on request.
