# Kafka Streams Topology Design (KSTD)

KSTD is an open standard for drawing Kafka Streams topologies and a companion Excalidraw library. The [public site](https://kstd.thriving.dev/) teaches the standard, shows worked examples and documents the notation.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md`.

## Where to work

- `website/` is the Astro 5 project. It uses Starlight and Tailwind CSS 3 and builds a static site for Vercel. The root `README.md` is the GitHub introduction. `website/README.md` is starter boilerplate.
- `website/src/content/docs/` contains the published MDX. Start with `index.mdx` for the landing page, `guide/03_kstd-standard.mdx` for diagram conventions and `notation/01_overview.mdx` for the component index.
- `website/src/globals.ts` holds the library version, the library download and install links, and other project links.
- `docs/design/` holds the roadmap and design drafts, including proposals for KSTD 2.0. The site does not publish them, and they are not the current standard.
- `lib/` holds versioned Excalidraw library releases. Preserve prior releases. These are large JSON exports, so inspect specific fields programmatically and avoid reformatting entire files.

## Local development and checks

Run package commands from `website/` with pnpm and the committed `pnpm-lock.yaml`. If pnpm picks up an unrelated parent workspace, use `corepack pnpm@10.22.0 --ignore-workspace` in place of `pnpm` below.

```sh
cd website
pnpm install --frozen-lockfile
pnpm dev                         # http://localhost:4321
```

For site changes, stop the dev server and run the following from `website/`. The repository has no CI workflows, so run these before pushing.

```sh
pnpm build                       # astro check && astro build
pnpm preview                     # optional, inspect the build; stop it before testing
pnpm exec playwright install chromium  # once per browser version, if missing
pnpm test:e2e                    # or target a spec, e.g. pnpm test:e2e e2e/navigation.spec.ts
```

- Build before running Playwright. Search uses the generated Pagefind index, and `e2e/redirects.spec.ts` reads `.vercel/output/config.json` during test discovery.
- `playwright.config.ts` serves `dist/` with `npx serve` and reuses an existing server on port 4321 locally. Keep that port free so tests exercise the current build.
- For visual changes, check the affected pages at narrow and wide widths. The configured browser suite covers desktop Chromium only.

## Editing the site

Paths below are relative to `website/`.

- Starlight generates the Guide and Notation sidebars from their directories. Follow the numbered filenames, set an explicit `slug` and `sidebar.order` in frontmatter, and link by public slug.
- Keep the page heading in MDX (usually `# {frontmatter.title}`) because `OPageTitle.astro` replaces Starlight’s default heading.
- Preserve published URLs and heading anchors. For route changes, update internal links, redirects in `astro.config.mjs` and assertions in `e2e/redirects.spec.ts`.
- Reuse shared components from `src/components/index.ts`. MDX pages handle layout with these and inline Tailwind classes. Global styles live in `src/tailwind.css`.
- Starlight overrides live in `src/components/overrides/O*.astro` and are registered in `astro.config.mjs`.
- To add a notation shape, save it as `src/assets/lib/components/<name>.svg`, add a `<LibraryComponent name="<name>" … />` entry to the matching page under `notation/` and list it in `notation/01_overview.mdx`. Unless an `img` prop is passed, the component finds the SVG by `name`, so a mismatch fails the build.
- Diagrams linked directly by URL live under `public/`.

## Library releases

1. Add the export to `lib/` under a new versioned filename.
2. In `website/src/globals.ts`, update `latestVersion`, `lib.filename` and `lib.download`. Each spells out the version separately.
3. Update the version badge assertion in `website/e2e/navigation.spec.ts`.
4. Update both `CHANGELOG.md` and `website/src/content/docs/guide/99_changelog.mdx`. The website keeps its own illustrated copy. Check the release notes and shape count (the length of `libraryItems`) against the export.

The one-click install URL points to Excalidraw’s library catalog and is separate from the GitHub download.

## Commits and pull requests

Use Conventional Commits for commit messages and PR titles. For PRs, follow `.github/PULL_REQUEST_TEMPLATE`, link the relevant issue or discussion and describe the checks you ran.
