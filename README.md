# Manav Doshi — Portfolio

Personal portfolio: research, projects, experience and skills.

Live site: https://manavdoshi.vercel.app

Built with React and Vite. All content lives in `src/data.js`.

```bash
npm install
npm run dev       # local server with hot reload
npm run lint
npm run build     # production build in dist/
```

Files linked from the site (CV, papers, certificates, notebooks) live in `public/` and are
served from the site root, e.g. `public/research/waste-segregation-paper.pdf` is
`/research/waste-segregation-paper.pdf`. The live site is hosted on Vercel; CI lints and
builds every push and pull request.
