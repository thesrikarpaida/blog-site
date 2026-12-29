# CLAUDE.md

Srikar Paida's personal blog, live at https://blog.srikarpaida.dev. Mostly security, sometimes other interests, about one post a week.

This repo is public, including this file. Keep it simple: the point is to write often, not to maintain a theme.

## Stack

- Astro, started from the official `blog` template. Static output, no server.
- Posts are Markdown files in `src/content/blog/`. RSS and sitemap come from the template.
- The home page is a short intro (the "about" text, in `src/pages/index.astro`) and the post list. There is no separate About page.
- Plain CSS in `src/styles/global.css` and component `<style>` blocks. No Tailwind, no React.
- Light and dark mode: use the colour variables in `global.css`, not fixed colours, so both keep working.
- Node 22.23.4 or newer, npm.
- Hosted on GitHub Pages. Every push to `main` builds and publishes through `.github/workflows/deploy.yml`.

## Commands

```bash
npm install        # first time only
npm run dev        # local preview at http://localhost:4321
npm run build      # must pass before any push
npm run preview    # serve the built site from dist/
```

Or with Docker, with nothing to install:

```bash
docker compose up --build                 # preview at http://localhost:4321
docker compose exec blog npm run build    # test the build on Node 22, while it is running
docker compose down
```

## Rules

- **Pushing to `main` publishes the site.** Do not commit or push unless I ask.
- Run `npm run build` after any change and fix errors before saying it is done.
- Ask before adding a dependency, an integration, or a feature I did not request (tags, search, comments, analytics).
- `site` in `astro.config.mjs` stays `https://blog.srikarpaida.dev`. Never set `base`; the blog is at the root of its own subdomain.
- Do not add a `CNAME` file. The custom domain is set in the repo's Pages settings, and GitHub ignores that file for Actions deploys.
- Commit `package-lock.json`. The deploy uses `npm ci`, which fails without it.

## Posts

The filename is the URL: `src/content/blog/my-post.md` is served at `/my-post/`. Use short lowercase names with hyphens. Do not rename a post after it is published, because that breaks its links.

```yaml
---
title: 'Post title'
description: 'One sentence. Shown in search results, link previews and RSS.'
pubDate: '2027-01-15'
# updatedDate: '2027-02-01'                    # only for real changes
# heroImage: '../../assets/my-post/cover.jpg'  # optional
---
```

- Put images in `src/assets/<post-name>/` and give each one alt text.
- Set the language on code blocks (`bash`, `python`, `c`) so they are highlighted.
- There is no draft setting. Anything on `main` is live, so keep unfinished posts on a branch or uncommitted.
- A branch pushed to this public repo can still be read by anyone.

### Helping me write

The ideas and the words are mine. Help me structure and organize them.

- Good help: outlining from my notes, reordering, pointing out gaps or unclear parts, tightening sentences, fixing grammar, checking technical claims.
- Do not write a whole post for me, and do not invent experiences, opinions, results or numbers. If something is missing, ask me.
- Keep my voice: plain, direct, not overselling. No em-dashes.
- Tell me honestly when a section is weak or a claim looks wrong.

### Check before publishing

Flag any of these in text, code, screenshots or image metadata:

- Keys, tokens, passwords, internal hostnames, private IPs, personal data
- Client or employer details
- Vulnerabilities that are not fixed or not cleared for disclosure
- Flags or solutions from CTFs that are still running

## Related sites

| Site | Repo | Notes |
|---|---|---|
| srikarpaida.dev | `thesrikarpaida/thesrikarpaida.github.io` | Portfolio. Astro, deploys from `master` |
| srikarpaida.dev/digest | `thesrikarpaida/digest` | Automated news digest. Jekyll, deploys from `main` |

These are separate repos. Do not change them from here.
