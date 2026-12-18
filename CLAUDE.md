## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## Project notes

- Content: articles in `src/content/greinar/<slug>/index.mdx` (→ /greinar/<slug>), categories in `src/content/flokkar/<slug>.yaml`, rating tables in `src/content/einkunnir/`. Schema in `src/content.config.ts`.
- Editor: Keystatic (`keystatic.config.ts`, component fields in `src/editor/components.ts`). Local storage in dev, Keystatic Cloud project `almannaromur/stada-gervigreindar` in production. Hosting: Vercel adapter; pages prerendered, only /keystatic routes on demand.
- Article MDX must stay editor-compatible: no `import` lines, no JS expressions/comments, no HTML tags, no GFM footnotes (sources are the `heimildir` frontmatter list + `<Ref n={…} />`). Components are passed globally by `src/pages/greinar/[slug].astro`.
- Image props are strings "/src/content/greinar/<slug>/<file>" (what Keystatic writes); resolve with `resolveImage` in `src/lib/images.ts`. Keystatic drops image values that don't start with `<publicPath>/<slug>/`.
- New component = `src/components/content/X.astro` + export in `index.ts` + entry in `src/editor/components.ts` (`npm run check` enforces the last two).
- Icons: Phosphor Icons only (brand guide), regular weight; Box icons in `src/lib/icons.ts`. Scale colours (red → green) shared by Rating, Box headers and the self-assessment: `scaleColors` in `src/lib/colors.ts`.
- Editor headings are levels 2–4 (level 1 is the article title). Keystatic writes empty selects as `icon=""` / `region=""` and unchecked boxes as `done={false}`; components treat these as unset.
- Box numbering (`icon="number"`) is a CSS counter: any other element at `.prose` level (or a `.columns`) resets it. Tight 4px stacking applies only to plain boxes of the same tone at `.prose` level; other consecutive boxes get 1rem.
- A draft never breaks the build: components show a notice in drafts (`Astro.locals.articleDraft`). Links to other articles (Sjá einnig, `tengt`) quietly leave out drafts and missing targets in published articles; missing data components (Einkunnatafla) still fail a published build.
- Sources: when `slod` is empty, URLs in `texti` are linked (`sourceHtml` in `src/pages/greinar/[slug].astro`), so one source can cite several pages. All source links open in a new tab (with a hidden „(opnast í nýjum flipa)“ for screen readers). Documents cited as sources (PDFs) live in `public/skjol/` and are linked by path, e.g. `slod: /skjol/<file>.pdf`; they open in the browser, not as a download. Author `role` is optional.
- `Fv*` components (`src/components/content/fullveldi/`) are the figures and cards of `hvad-er-gervigreindarfullveldi` (article-specific; labelled "Fullveldi: …" in the editor). Its recurring "thread" (three numbered lines) has its labels, pillar names and the still-open line 3 label in `fullveldi/thread.ts`; the article's mark (empty, half and full circle) is the `circles` box icon in `src/lib/icons.ts`, drawn by `FvCircles`. Hanging numerals use the margin only at 64rem and up.
- One-off article designs: `src/layouts/articles/index.ts` maps a slug to a page of its own, used instead of the standard article page (no contents list, reading time, sources or related articles unless that page draws them). The article stays an ordinary entry (editor, lists, search, drafts); a renamed slug falls back to the standard page. `chatgpt-i-yfirburdastodu-a-islandi` (Gallup 2026) uses `GallupArticle.astro` with the `Gallup*` components (`src/components/content/gallup/`, "Gallup: …" in the editor, styles in `gallup.css`), ported from its HTML draft.
- If the editor (/keystatic) fails in dev with "lodash/debounce … does not provide an export named 'default'", Vite's dependency cache is stale: stop the dev server, delete `node_modules/.vite`, start it again.
- Links in article text go through `src/components/ArticleLink.astro` (passed as `a` to the MDX content in `src/pages/greinar/[slug].astro`): links to other sites and to `/skjol/` open in a new tab with a hidden „(opnast í nýjum flipa)“; links within the site (articles, /sjalfsmat, anchors) stay in the tab. The header's Almannarómur.is link opens in a new tab too.
- Homepage „Nýjast“: up to 3 articles picked in `src/content/forsida.yaml` (Keystatic singleton Uppsetning → Forsíða), in that order, then the newest published fill the rest (`getHomeArticles` in `src/lib/content.ts`). Drafts and missing picks are skipped; nothing marks a pick on the page.
- Article pages get an „Efnisyfirlit“ (`src/components/TableOfContents.astro`) from the Markdown h2 headings only (no h3s, no component headings like Box titles), plus Heimildaskrá. Text before the first h2 becomes „Inngangur“ (anchor on `.prose`); a Disclosure there doesn't count. No h2s, no contents. Sticky in the left column under „Til baka“ from 75rem (clear of the fullveldi hanging numerals), a fold-out box above the text below that.
- Article cards (`ArticleCard.astro`: homepage, category pages, Tengt efni, Næsta grein) show the author and date.
- Reading time („X mín lestur“) is hidden for now (commented out in `src/pages/greinar/[slug].astro`) until it's calculated better. When shown, it's in the article header only, never on cards: `readingMinutes` in `src/lib/content.ts` (words in the MDX body ÷ 200, rounded up, min 1; component tags count only their quoted attribute values, link addresses don't count).
- Search („Leit“, `src/pages/leit.astro`, linked from the header): runs in the browser over a JSON index in the page (published articles only: title, summary, text from `articleText`, author, tags). Every word must match; case and accents are ignored; results are the usual `ArticleCard`s, title hits first. The query lives in `?q=`.
- Old addresses and draft URLs stay as they are: drafts are shared by direct link.
- Skoðanapistlar is a kind of article, not a topic: an opinion piece has a topic as its `category` plus `opinion: true` (editor checkbox „Skoðanapistill“). It's tagged „Skoðanapistill“ (`OpinionTag.astro`) on cards and the article page, and the Skoðanapistlar category page lists every opinion piece, each card in its topic (`categoryArticles`/`opinionCategoryId` in `src/lib/content.ts`). Picking Skoðanapistlar itself as the category shows a notice in drafts. Keep the category's spelling „Skoðanapistlar“.
- BarChart: bars marked `highlight` (editor „Áhersla“) are drawn in full colour; with none marked, the last bar is (year series). Values may be decimals („60,7%“).
- `Disclosure` (e.g. "Hagsmunir") renders nothing while empty, so it can sit in an article before its text exists.
- The self-assessment (`SelfAssessment.astro`, text in `src/data/sjalfsmat.ts`) is also the page `/sjalfsmat`, which follows the EU AI Act article's draft status (noindex + left out of the sitemap in `astro.config.mjs`).
- Design tokens in `src/styles/tokens.css` come from the Figma design system ("Vefskýrsla Sept"). Figma exports live in `design/` (git-ignored).
- Markdown is processed by Sätteri (Astro 7 default), configured in `astro.config.mjs`.
- Text is Icelandic: keep `lang="is"`, „…“ quotes, and don't "fix" content wording without asking.
- Link previews: an article's optional `ogImage` (editor „Mynd þegar grein er deilt“, stored next to the article) is cropped to a 1200×630 JPG for `og:image`/`twitter:image` (`articleOgImage` in `src/lib/images.ts`, `image` prop of `BaseLayout`); without one, pages use `public/og.png`.
- Accessibility (target WCAG 2.2 AA): `npm run check:a11y` scans the built site with axe at 1280 and 320px and fails on A/AA errors and sideways scroll at 320px (needs `npm run build` first; in a container with a preinstalled browser set `CHROMIUM_PATH`). Known, accepted barriers are listed in `KNOWN_BARRIERS` in `scripts/check-a11y.mjs` and reported, not failed: the muted grey text (`--color-text-muted`) is kept by decision and will be named in the accessibility statement.
- Category colours have two roles: `--cat-text` for surfaces (backgrounds, borders, icons) and `--cat-ink` for words (the `ink` shade in `src/lib/colors.ts`, at least 4.5:1 on the page and on the category's tinted boxes). Text in a category colour always uses `--cat-ink`.
- `Figure` needs a description (`alt`): an empty one logs a build warning and shows a notice in drafts. `Lang` (editor mark „Erlent mál“) wraps a passage in another language so screen readers pronounce it right; not for single loan words or names.
