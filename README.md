# ethanmartinez.dev

**Live: [ethanmartinez.dev](https://ethanmartinez.dev/)**

My personal portfolio site, with projects and case studies.
Built with Astro and TypeScript. Fully static with no client-side JavaScript, deployed to GitHub Pages.
Each project is a Markdown file, and its frontmatter feeds the home page list.

- `src/content/projects/*.md` — one file per project. Frontmatter feeds the home page list; the body is the case study page.
- `src/pages/index.astro` — the home page.
- `src/layouts/Base.astro` — HTML shell and design tokens.

```sh
npm install
npm run dev
```
