# s1m0n3rdx

Personal blogfolio. Astro 7, PandaCSS, TypeScript strict, bilingual EN/FR.

## Stack

- **Framework** - Astro 7
- **Style** - PandaCSS
- **Content** - MDX + Content Collections
- **Icons** - Iconoir / developer-icons / simple-icons
- **i18n** - Built-in Astro i18n (EN/FR)
- **RSS** - @astrojs/rss
- **Linting** - ESLint + Prettier
- **Type checking** - TypeScript strict

## Commands

| Command | Action |
| :--- | :--- |
| `npm install` | Install dependencies |
| `npm run dev` | Dev server at `localhost:4321` |
| `npm run build` | Production build |
| `npm run preview` | Preview build |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |
| `npm run typecheck` | Astro check |

## Environment variables

Copy `.env.example` to `.env` and fill in your values.

| Variable | Required | Description |
| :--- | :--- | :--- |
| `SITE_URL` | Yes | Your site's base URL (e.g. `https://your-domain.com`) |
| `SPOTIFY_CLIENT_ID` | No | Spotify app credentials for the "now playing" pill, used by the Worker (`worker/index.ts`) at runtime. Set them as Worker secrets in production and in `.dev.vars` locally. |
| `SPOTIFY_CLIENT_SECRET` | No | See above. |
| `SPOTIFY_REFRESH_TOKEN` | No | Refresh token for your Spotify account (scopes `user-read-currently-playing`, `user-read-recently-played`). |
| `UNDER_CONSTRUCTION` | No | Set to `true` to replace every page with an "under construction" page (modern theme, `noindex`, empty RSS, no sitemap). Read at build time: redeploy after changing it. |

## Themes

The site ships three themes. Only **manga** is live, at the root URLs. **modern** and **classic** are not reachable on the site anymore, but their code is still here if you want to reuse one.

### Where they are

| Theme | Code | URLs once enabled |
| :--- | :--- | :--- |
| manga | `src/themes/manga/` + `src/pages/` | `/`, `/fr` |
| modern | `src/themes/modern/` | `/modern`, `/fr/modern` |
| classic | `src/themes/classic/` | `/classic`, `/fr/classic` |

Each theme folder has `layouts/`, `views/` and `components/`. For modern and classic, the routes are in `pages/en/` and `pages/fr/` inside the theme folder (not in `src/pages/`). Colors and fonts live in `panda.config.ts`, under the `_classic` / `_manga` conditions (modern is the base value).

### Try them locally

1. In `src/themes/enabled.ts`, set `export const enabledThemes: Theme[] = ["manga", "modern", "classic"];` Keep `"manga"`, it is always served at the root; add one or both of the others.
2. Run `npm run dev` and open `localhost:4321/modern` or `localhost:4321/classic`.
3. The theme switcher (1 · 2 · 3) shows up in the header as soon as more than one theme is enabled.

Only the manga pages go in the sitemap and every theme points its canonical to the manga URL, so enabling the others doesn't create duplicate content.

### While they are disabled

Their pages are not built, and the build writes `dist/_redirects` so old links (`/modern/about`, `/fr/classic/blog`…) send visitors to the manga page with a 301. Redirects only work once deployed on Cloudflare: in `npm run dev`, those URLs return a 404.

## Docs

- [Spotify "now playing"](./docs/spotify/README.md) - Worker endpoint, Spotify app setup, secrets
- [Link preview image](./docs/og-image/README.md) - regenerate `public/og.png`

## License

The code is released under the [MIT](./LICENSE) license.

The content is not: articles, void entries, project write-ups, photos and images
(`src/content/`, `src/assets/`, `public/`) are © Simon Diouf, all rights reserved.

## Inspirations

### Manga theme

- One Piece (wanted poster), JoJo's Bizarre Adventure (*To Be Continued*, ゴゴゴ) and manga printing itself: screentones, speed lines, speech bubbles, one red.

### Modern theme

- [romainlanz.com](https://romainlanz.com/) - Romain Lanz

### Classic theme

- [sleek-portfolio](https://github.com/ramxcodes/sleek-portfolio) - ramxcodes
- [blog](https://github.com/Christopher2K/blog) - Christopher2K
- [puang](https://github.com/puang59/puang) - puang59
