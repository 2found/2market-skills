# Fixes, by check

One entry for each check id in `audit.json`.

Before you edit:

- Change the source the site is built from, not the build output (`dist/`,
  `build/`, `.next/`, `out/`, `_site/`), unless there is no source.
- Use the framework's own setting (Next.js `metadata`, an Astro layout, Hugo or
  Jekyll front matter) before a hand-written tag.
- Files served at the site root go in the framework's public folder (`public/`,
  `static/`, or the folder root for plain HTML).
- Titles and descriptions come from words already on the page.

## Files to leave alone

They run code or hold secrets. If a fix needs one of them, such as a redirect
in `netlify.toml`, explain it and let the person decide.

- `.github/`, `.gitlab/`, `.circleci/`, `.husky/`, `.vscode/`, `.devcontainer/`
- `.env` files, and files whose names start with `.git`
- `package.json`, lockfiles, `.npmrc`, `Makefile`, `Dockerfile`,
  `netlify.toml`, `vercel.json`, `wrangler.*`, `firebase.json`
- Scripts: `.sh`, `.ps1`, `.bat`, `.cmd`

## Search

**`seo.https`** No file fix. HTTPS is set where the site is hosted. Name the
host if you can tell which one it is.

**`seo.status`** No file fix. A page with an error may be gone on purpose. The
person chooses: restore it, redirect it, or take it out of the sitemap.

**`seo.title`** Give each page a title: its main heading, then the site name if
both fit in 60 characters.

**`seo.title.length`** Bring it to 10 to 60 characters. Drop a tagline or a
repeated site name first. Don't stuff in keywords.

**`seo.title.unique`** Name what is on each page. If the layout sets one title
for all pages, make it use the page's own.

**`seo.description`** One plain sentence of 50 to 160 characters from the page's
opening text, in `<meta name="description">`. Each page gets its own.

**`seo.h1`** One `<h1>` that names the page's subject. If there is none, promote
the top heading. Turn extra ones into `<h2>`. Keep the classes so the look
stays the same.

**`seo.canonical`** `<link rel="canonical">` in the layout, with the full https
address built from the page's own path. Keep the site's choice of `www` or not.

**`seo.robots`** Create `robots.txt`, or remove a blanket `Disallow: /` for `*`.
Keep every other rule.

```
User-agent: *
Allow: /

Sitemap: https://<host>/sitemap.xml
```

**`seo.sitemap`** Turn on the framework's sitemap if it has one. Otherwise write
`sitemap.xml` with the full addresses of the public pages, and link it from
`robots.txt`.

**`seo.indexable`** Remove `noindex` from the listed pages. Leave it on pages
that are private on purpose (admin, thank-you, drafts) and say so.

**`seo.lang`** `<html lang="…">` in the language of the text.

**`seo.viewport`** `<meta name="viewport" content="width=device-width, initial-scale=1">`.

**`seo.og`** Add `og:title`, `og:description`, `og:url` and `og:type` to the home
page. Add `og:image` only if the site already has a suitable image.

**`seo.img.alt`** Needs the person's words. List the images and suggest a text
for each one you can see, then ask.

## AI assistants

**`aeo.crawlers`** Remove the `robots.txt` rules that block the crawlers
assistants use to answer questions: OAI-SearchBot, ChatGPT-User,
Claude-SearchBot, Claude-User, PerplexityBot and Perplexity-User. Leave training
crawlers (GPTBot, ClaudeBot, Google-Extended) as they are: that is the person's
choice and doesn't affect this check. If a comment shows the block is
deliberate, ask first.

**`aeo.llmstxt`** Create `llms.txt` at the site root: `# <site name>`, a `>` line
saying what it is and who it is for, then `## Pages` with a short list of
`- [Title](https://<host>/path): one line`.

**`aeo.jsonld`** Fix the JSON-LD block that doesn't parse, often a trailing comma
or an unescaped quote. If there is none, the `aeo.schema` fix adds it.

**`aeo.schema`** One JSON-LD block on the home page: `Organization` for a
company, or `SoftwareApplication`, `WebApplication` or `Product` for a product.
Give `name`, `url` and `description`. Add `logo`, `sameAs` and `offers` only
when the site shows them.

**`aeo.questions`** Needs the person's words. Suggest questions buyers ask, and
let them write or approve the answers.

**`aeo.text`** No quick file fix. The page is empty until scripts run, so it
needs prerendering or server rendering. Name the framework setting that does it
if you know it.

**`aeo.headings`** Suggest section headings for the long pages, and ask before
adding them.

**`aeo.about`** The person decides whether to have an About or Pricing page, and
what it says. If they have one, link it from the home page.
