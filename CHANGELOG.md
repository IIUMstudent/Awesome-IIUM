# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Upgraded every dependency to its latest release, including Astro 7.4,
  Starlight 0.43, Biome 2.6, Vitest 5, Playwright 1.65 and @vite-pwa/astro 2.
  pnpm is now 12 (settings moved to `pnpm-workspace.yaml`), CI runs on Node 24,
  and overrides clear the css-what and KaTeX advisories.
- Dependabot keeps itself unblocked: Biome updates get their own pull request,
  updates wait two days (pnpm refuses releases under a day old), and an update
  that cannot merge automatically is labelled `needs-human` with a comment.
- The weekly link check skips hosts that fail for server-side reasons
  (campus-only sites and incomplete TLS chains, listed in `.lycheeignore`)
  and no longer counts timeouts from GitHub's runners as broken; the links
  stay in the guide.
- The content refresh can run on a Claude Pro or Max subscription token
  (`CLAUDE_CODE_OAUTH_TOKEN`) as well as an API key.
- Link check from the campus network (2026-12-10/11): replaced or removed links
  to sites that no longer exist (prereg1, passwordreset, servicedesk, ezproxy,
  censerve, radio, dev, the old ARD page, iStack help pages, programme pages and
  the campus-map page), moved `/v2/` links to their current paths, and marked
  sites that open only on the campus network. Official Sources now lists about
  30 more centres, offices, divisions, institutes and research services.
- Fixed the 404s still open from the automated link report (#58): KOE, KICT and
  AIKOL pages, the admissions page, the official YouTube channel in all four
  translations and the IIUM Schedule repository. Removed gomaluum (repository
  deleted) and pointed the i-Ma'luum entry at its maintained successor.
- New look based on the IIUM Brand Toolkit: IIUM turquoise and gold, slab-serif
  headings, a gold header rule and a landing page with section cards
  ([DESIGN.md](DESIGN.md)).
- Replaced the logo, which reused IIUM's official partner banner, with the
  project's own book logo, plus new app icons and a link preview image.

### Added

- Student Union section in Student Life, plus I-FIRST (help desk tickets) and
  iKnow (IIUM knowledge portal) in Official Sources and IT & Accounts.
- Search engine and link preview improvements: every page now has its own title,
  description and share link (before, every page shared the home page's),
  structured data saying the site is about IIUM (also UIA/UIAM), and
  breadcrumbs. English copies under untranslated languages point to the English
  page and are left out of the sitemap. Adds `/llms.txt` for AI assistants and
  optional Google, Bing and Yandex verification (MAINTAINING.md).
- DESIGN.md, AGENTS.md and a `pnpm lint:design` check that keeps colours and
  fonts on the theme tokens.
- Dark-mode accessibility tests.
- The monthly content report flags changes to IIUM's brand toolkit.

### Fixed

- The monthly content report no longer lists WordPress feeds, assets and APIs as
  missing sites, and counts a multi-site host as known once one of its sites is
  in the guide. Staff-only and dead hosts it found are now ignored.
- The live site had stopped updating since February: deploys pushed a `gh-pages`
  branch, but GitHub Pages publishes from GitHub Actions. The deploy workflow
  now publishes with `actions/deploy-pages`.
- Visitors saw the previous deploy until they reloaded, because the service
  worker served every page from its cache first. Pages and data now come from
  the network first and fall back to the cache only when offline, and phones no
  longer download every page on their first visit.
- The offline notice can no longer show while online: it is only added to the
  page while the browser is offline.
- Dashboard: the note box rendered as a raw `[!NOTE]` quote, the update interval
  was wrong (it's every 3 hours), status times were shown in UTC without a time
  zone, bots topped the Hall of Fame, and names and activity titles were cut
  off.
- Note and tip boxes use the brand turquoise and gold instead of Starlight's
  blue and purple.
- The offline notice no longer peeks over the page on phones while online.
- Colour contrast of the "NEW" badge and the next-prayer card.
- Form fields have borders you can see (3:1), and the error box's details panel
  has a background in dark mode.
- Prayer time cards were unstyled: they are drawn by script, so the component's
  scoped styles never reached them.
- Contrast of the error box heading in light mode and of the highlighted
  next-prayer card in dark mode.

### Planned

- Complete translations for all supported languages
- Enhanced accessibility features
- Performance monitoring and optimization
- Rate limiting for external API calls
- TypeScript migration for components
- Comprehensive test suite
- Developer contribution analytics

## [1.0.0] - 2026-02-03

### Added

- Initial release of Awesome IIUM
- Comprehensive resource collection for IIUM community
- Multi-language support (English, Bahasa Melayu, Arabic, Chinese, Japanese)
- Starlight documentation theme with built-in search
- Progressive Web App (PWA) support with offline capability
- Automated CI/CD with GitHub Actions
  - CodeQL security scanning
  - Dependency security audits
  - Awesome list linting
  - Link checking
  - Status monitoring
- Responsive design with mobile support
- Prayer times integration via Aladhan API
- Campus map component
- GPA calculator utility
- Activity feed from GitHub
- Student leaderboard
- Status dashboard
- Contributing guidelines and code of conduct
- Comprehensive documentation
  - Setup guide with troubleshooting
  - Content guidelines with quality standards
  - Translation guide with per-language instructions
  - Issue tracking documentation

### Infrastructure

- Built with Astro 5.17.1
- Styled with modern CSS
- Biome for code quality
- Prettier for consistent formatting
- Markdownlint for documentation standards
- Workbox service worker for PWA features
- GoatCounter analytics for privacy-first tracking
