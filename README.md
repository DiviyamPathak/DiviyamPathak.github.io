# Diviyam Pathak — personal site

A unified Hugo website for the portfolio, selected projects, technical writing and blog.

The site uses Nuno as its Hugo foundation. The visual layer borrows the restrained pixel / ASCII language of Digio: square-edged controls, pixel-like details and monospaced metadata, while keeping Nuno's readable article typography and navigation.

## Local development

Requirements: Hugo Extended 0.158.0 or later, and Go 1.21 or later for Hugo Modules.

~~~sh
git clone https://github.com/DiviyamPathak/DiviyamPathak.github.io.git
cd DiviyamPathak.github.io
git switch unified-hugo-nuno-pixel
hugo mod get
hugo server
~~~

Open http://localhost:1313/.

Production build:

~~~sh
hugo --minify --printPathWarnings --printI18nWarnings
~~~

The generated website is written to public/.

## Where to change content

| What | Where |
|---|---|
| Site title, base URL, palette, profile bio, navigation, social links | hugo.toml |
| Homepage recent-writing list | Automatically generated from content/posts/ |
| About page | content/about.md |
| Résumé data | data/resume.yaml |
| Projects landing page | content/projects/_index.md |
| Individual project pages | content/projects/*.md |
| Technical articles and blog posts | content/posts/*.md |
| Archive page | content/archives.md |
| Search page | content/search.md |
| Pixel / Nuno styling overrides | layouts/partials/head.html |
| Project listing layout | layouts/projects/list.html |
| Portrait image | assets/images/profile-pixel.png (set params.portrait in hugo.toml) |\n| Favicon | static/favicon.svg |

### Adding a blog post

Create a Markdown file under content/posts/ with Hugo front matter:

~~~yaml
---
title: "Article title"
date: 2027-01-02
description: "A short summary used in previews and metadata."
categories: ["Systems"]
tags: ["linux", "debugging"]
---
~~~

Write the article body below the front matter. The homepage, writing list, archive, RSS feed and search index are generated automatically. There is no separate JSON index or metadata file to maintain.

### Updating résumé details

Edit data/resume.yaml. The résumé layout reads its sections from this file. Remove a section if it is not needed; the theme omits missing sections rather than showing empty headings.

### Updating projects

Add or edit Markdown pages under content/projects/. The weight field controls display order; stack appears in the project list, and repo identifies the source repository.

## How the repository renders

1. Hugo reads hugo.toml and resolves Nuno through Hugo Modules.
2. Markdown under content/ becomes pages and sections.
3. Data in data/resume.yaml supplies the résumé layout.
4. Nuno templates render the homepage, article pages, archives, search and navigation.
5. The site-level head partial adds the pixel-inspired CSS layer after Nuno's base styles.
6. Hugo writes static HTML, CSS assets, search JSON, RSS and sitemap output into public/.

The GitHub Actions workflow builds every pushed branch and pull request and uploads the generated public/ directory as an artifact. It does not deploy the site. Production deployment remains a separate, deliberate step after review.

## Content migration

The seven published articles from the previous AWS-hosted blog repository have been moved into content/posts/. Their Markdown bodies are retained; the old filename index and metadata JSON are no longer needed. The empty post5.md placeholder was not treated as a published article. The original Markdown files had no publication-date front matter, so the new date fields are archival fallbacks based on source repository history; replace them with original publication dates if known.

The original blog repository and its AWS deployment configuration have not been modified by this migration.

## Profile portrait

The Nuno profile layout accepts a portrait from assets/ or static/. Once the original photo is supplied, place the pixelated export at assets/images/profile-pixel.png and set params.portrait to images/profile-pixel.png in hugo.toml. The site CSS uses nearest-neighbour rendering for that asset.

## Theme and visual references

- Nuno: MIT licensed — https://github.com/that-daniel/nuno
- Digio: GPL-3.0 — used as a visual reference only; its source code and assets are not copied into this repository.

## Deployment

No deployment is configured in this branch. Review the generated artifact and the site first. After approval, configure GitHub Pages to use GitHub Actions and add a deployment job to .github/workflows/hugo.yml.