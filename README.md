# blog-site

Source for [blog.srikarpaida.dev](https://blog.srikarpaida.dev), Srikar Paida's personal blog. Mostly security, sometimes other interests.

Built with [Astro](https://astro.build). Posts are Markdown files in `src/content/blog/`.

```bash
npm install
npm run dev      # http://localhost:4321
npm run build
```

Or with Docker, with nothing to install:

```bash
docker compose up --build                 # preview at http://localhost:4321
docker compose exec blog npm run build    # test the build on Node 22, while it is running
docker compose down
```

Pushing to `main` publishes the site to GitHub Pages.
