# v3ndettaaa — personal portfolio

A single-file personal portfolio: projects, a small drawing pad, and a short
about section. No framework or build step — just `index.html`.

Live at https://v3ndettaaa.github.io/ (GitHub Pages, served from the `main`
branch root of this repository).

## Preview

```sh
python3 -m http.server 4173
```

Open http://localhost:4173.

Star counts are fetched from the unauthenticated GitHub API at load time,
with the numbers baked into the page kept as a fallback.
