# Durga Prasad Sunkara — Portfolio

Personal portfolio for my DevOps, Platform Engineering and SRE work.

**Live site:** https://sunkaradp.github.io  
**GitHub:** https://github.com/sunkaradp  
**LinkedIn:** https://www.linkedin.com/in/dpcloud/

The site is built with Jekyll and the [portfolYOU remote theme](https://github.com/YoussefRaafatNasry/portfolYOU), with custom HTML/CSS for the landing page and project presentations.

## What the site covers

- Professional profile and contact links
- Career timeline and education
- Selected engineering projects with case studies, demos and source links
- Technical skills and résumé

Project descriptions distinguish implemented functionality from experiments, planned work and known limitations. The portfolio is a presentation layer; the linked repositories remain the source of truth for implementation details and verification evidence.

## Repository structure

```text
_config.yml                 Jekyll configuration and remote theme
_includes/landing.html      Custom homepage layout and styles
_data/timeline.yml          Experience timeline
_projects/                  Project collection and case-study content
pages/                      About, projects and blog pages
assets/css/custom.css       Site-wide style overrides
assets/images/projects/     Project preview images
resume.pdf                  Downloadable résumé
```

## Updating content

- Edit `_data/timeline.yml` to update roles, dates and experience summaries.
- Edit the relevant Markdown file in `_projects/` to update a project card and its case study.
- Edit `pages/about.md` for the About page.
- Edit `_includes/landing.html` for the homepage layout and custom styling.
- Keep project claims aligned with the linked repository README and its current implementation status.
- Replace `resume.pdf` only with the current résumé intended for public sharing.

## Local preview

The site uses Jekyll, the `jekyll-remote-theme` plugin and `jemoji`. With Ruby and RubyGems installed, install the site dependencies and start the local server:

```bash
gem install jekyll jekyll-remote-theme jemoji
jekyll serve
```

Open the local URL printed by Jekyll. The repository currently relies on GitHub Pages/Jekyll and a remote theme rather than a checked-in application build.

## Publishing

The repository is configured as the GitHub Pages user site `sunkaradp.github.io`. Publishing follows the repository's GitHub Pages configuration. Check the Pages deployment status in the repository after changes.

## Content and privacy

Only publish information, documents and images intended for public access. Do not add private thesis material, employer-confidential information, credentials, access tokens, customer data or internal infrastructure details.

## Accuracy

Project pages describe the current scope and link to source repositories. Planned capabilities are identified as planned; demonstrations are not presented as production deployments or customer adoption.
