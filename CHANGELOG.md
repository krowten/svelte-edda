# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[SemVer](https://semver.org) once the package leaves 0.x.

## 0.3.0 - 2026-12-24

- `width: wide` in the frontmatter of a landing page lines its content up with the header. Without
  it the column stays 1024 pixels wide.
- Every page ends with a small "Built with svelte-edda" link. `credit: { text, link? }` in the config
  puts a line of your own there, such as a copyright notice, and `credit: false` removes it.
- `author` in the config names who writes the docs in the structured data of the pages, which also
  carries `ogImage` now.
- `llms.txt` and `llms-full.txt` start with the home page when the sidebar leaves it out, instead of
  ending with it.

## 0.2.0 - 2026-11-26

- **Breaking:** a `logo` takes the place of the title in the header instead of standing beside it,
  so draw the name into the image. Its text alternative is the site's `title`; the `alt` field is
  gone.
- The site title in the header is a step larger (`text-xl`).

## 0.1.0 - 2026-11-26

First public release.

- `svelte-edda dev`, `build`, `preview`, `check`, `generate` and `guide`: a `docs/` folder of plain
  Markdown becomes a static site, without Svelte or Vite in your project.
- Components as HTML comments around Markdown; built-in tabs, cards, steps and hero; your own
  Svelte components, interactive ones hydrated as islands; ` ```svelte live ` demos.
- GitHub alerts, Shiki highlighting with copy buttons, link checks with file and line.
- Tailwind theme restyled with `@theme` tokens (`--color-accent-*`, `--color-base-*`, fonts) and a
  CSS file of your own.
- Languages as folders with fallback to the default one, interface strings in English, Russian and
  German; archived versions built from git tags.
- Generated pages: props tables of Svelte 5 components with `svelteComponents()`, or any command
  such as TypeDoc; `check` reports committed pages that went stale.
- Pagefind search, sitemap, `robots.txt`, social cards, canonical URLs, `hreflang`, structured
  data; every page also served as `.md`, plus `llms.txt` and `llms-full.txt`.
