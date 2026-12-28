## Musical-Creativity-with-Perl

- The book manuscript was substantially expanded and reworked, with new or revised material across the introduction, most chapters, the glossary, appendix content and the table of contents.
- Several chapter scripts were updated to match the text, including work on scales, harmony, rhythm, song structure, humanisation and stochastic rhythm examples.
- The repository structure was tidied up: many example scripts were renamed into a consistent chapter-based `code/` layout, and some supporting files such as `cpanfile` were moved or adjusted.
- There were a few small bug fixes and wording tweaks in the code and README, but the month was dominated by documentation and layout work rather than major new runtime features.

---

## Paste

- Added documentation to the README explaining cloud database trade-offs, likely to help users make informed deployment choices.
- This was a very small month of work overall, with no code, test, or build changes visible in the log.

---

## WIP-manuscript-dbic

- The month was dominated by substantial documentation and example work across the later chapters, especially chapters 13–20, with many README sections rewritten and expanded and a large number of new example scripts added.
- Chapter 13 was fleshed out with a full hooks and lifecycle walkthrough, including new schema components, service/integration code, domain models and tests covering audit, hooks, bulk operations and order rules.
- Chapters 14 and 15 added broader “bringing it all together” material: service-layer and repository examples, deployment/versioning workflows, Sqitch and DBIC deployment handler examples, plus tests for activation, order processing and schema versioning.
- Chapter 16 introduced multi-tenant and access-control patterns such as row-level restrictions, separate databases and search-path handling, with supporting examples and tests.
- Later chapters also covered practical DBIx::Class usage and performance topics, including async/database access patterns, prefetching, transactions, large resultsets, helpers, monitoring, and index/CTE/window-function examples; these changes were extensive rather than small.

---

## adserver

- Added a major v0.8.0 release introducing a split storage model: a new SQLite-backed catalogue alongside Firestore event tracking, plus supporting schema, model and history changes.
- Expanded operational tooling substantially, including scripts for catalogue management, Firestore export/replay, PostgreSQL archiving, backups, reconciliation and portable dumps.
- Improved deployment and container support with updated Docker/Cloud Run build and deploy scripts, clearer deployment documentation, and refreshed configuration for reverse proxy and TLS handling.
- Continued earlier December work on PostgreSQL support and migration, including a transactional MariaDB-to-PostgreSQL migration utility, non-destructive PostgreSQL schema, and related dependency/configuration updates.
- Smaller fixes and polish included redirect attribution/display labels, crawler exclusion, narrow iframe layout fixes, and a few test and documentation updates.

---

## app-perldiver

- Added a small set of late-year fixes and tidy-ups, including changes to the plugin role and a substantial rewrite of the `countfiles` test.
- Brought in some older work that had not previously been merged, adding the main `PerlDiver` module, a mock auth client, and a bundled database file.
- Refactored and expanded the application code and plugin handling, with updates across the CLI, app, auth client, `CountFiles` and `PodCoverage` plugins, plus related tests.
- Updated generated/output and template files, and made minor housekeeping changes such as ignoring additional files.
- The CI workflow was also adjusted to use a newer `shogo82148/actions-setup-perl` release.

---

## azofliv

- Converted the site into a read-only Jekyll archive for GitHub Pages, with a substantial reorganisation of the documentation and site structure, plus new layouts, includes, data files and generated tip pages.
- Added archive-specific configuration and deployment support, including GitHub Pages workflow updates, a Ruby version pin, and a custom domain setup for `a-zoflivingtogether.com`.
- Moved the old interactive CGI content into a `legacy/` area and simplified the public-facing pages accordingly.
- Added supporting scripts and tests for exporting tips and checking the site, alongside updated maintainer and README documentation.
- The month’s work was fairly large and structural rather than a series of small fixes.

---

## balham.org

- Migrated the site to the “Minimal Improvements” setup, with corresponding configuration and styling changes in the docs build.
- Removed several old site components, including AdSense-related data and sidebar/footer include files, plus a table-of-contents include.
- Updated the README to reflect the new setup and site structure.
- Added documentation covering site maintenance and publishing, so the month was mainly configuration and documentation work rather than feature development.

---

## blog.dave.org.uk

- The site was effectively set up from scratch at the start of the month, with the Jekyll build, GitHub Actions deployment workflow, configuration, CNAME, Gemfile and a large set of existing comment data added.
- The theme was updated to Minimal Improvements v0.5.0, with corresponding configuration and homepage tweaks.
- A new post about filling Olympic swimming pools was published, including a substantial write-up and an accompanying image.
- A small follow-up edit added an extra paragraph to that post.

---

## claphamshopfronts

- Added several new shopfront entries and photographs, including the former International Alert offices, the former NatWest and seasonal Christmas tree shop, and Volte, with the site index and photo listings updated accordingly.
- Updated the Volte entry after ingestion to correct the fascia description to white.
- Added a site-wide favicon and made the small supporting template/README changes needed to include it across the generated pages.
- Overall, December’s work was mainly content ingestion and site regeneration, with a small amount of metadata correction rather than larger feature or build changes.

---

## cool-stuff

- Updated the site to Minimal Improvements v0.6.1, with small documentation/configuration tweaks in `README.md`, `AGENTS.md`, `docs/_config.yml` and `humans.txt`.
- Added two new entries to the site data for “cool stuff” sites.
- Overall, December’s changes were small and mostly focused on site maintenance and content updates.

---

## cpan/app-feeddeduplicator

- Added per-feed entry limits, with corresponding updates to the main module and publisher logic, plus a new test file covering the behaviour.
- Tightened the ordering test around overall limits, suggesting some refinement of the new limit-handling logic.
- Updated the README to document the new per-feed limits feature.
- Bumped the distribution to version 0.5.0 and refreshed the changelog; overall, the month’s work was fairly small and focused on this one feature.

---

## cpan/app-linksite

- Released v0.3.0, with small updates across the main modules and the changelog.
- Improved the site’s responsive design by revising the CSS.
- Fixed a test-related issue and adjusted the distribution metadata accordingly.
- Updated the GitHub Actions workflow to use a newer `actions/upload-artifact` release.

---

## cpan/perlanet

- December was a fairly small month overall, with most of the work landing in a 3.4.0 release preparation.
- Fixed Atom self-links, added regression tests for generated XML, and documented the public URL override.
- Expanded contributor-facing documentation, including guidance for contributors and coding agents, plus some related cleanup in the main scripts and config traits.
- Made a couple of build and deployment tweaks, including version bumps in the Dockerfile and CI Perl setup.

---

## data

- Added and configured seven writing feeds, with the feed data now set to retain ten entries.
- Updated the site to use `data.davorg.dev` for GitHub Pages.
- Added a new workflow to generate, validate and publish recent writing every six hours.
- Made a small configuration change to use the new `max_entries_per_feed` setting.

---

## dave.org.uk

- Reworked the site’s photo/gallery area quite substantially: replaced Juicer with a static Instagram gallery, added new gallery rendering code, CSS and supporting scripts, and updated the deployment workflows to build and publish it.
- Improved gallery handling and presentation with support for HTTPS image URLs, tighter caption disclosure, smaller labels, collapsed extra caption paragraphs, and dates shown beneath gallery images.
- Switched the site to the Minimal Improvements theme and adopted the released widgets, with corresponding configuration and template clean-up.
- Added and expanded documentation for the new Instagram/gallery setup, plus a small tweak to the photos page.
- Weekly data builds continued through the month, refreshing generated site data.

---

## davecross.co.uk

- Switched the site over to the Minimal Improvements theme, including updating the footer notice and removing now-unneeded custom footer, analytics and styling overrides.
- Added a small amount of site maintenance and deployment documentation, with corresponding updates to the contributor instructions and README.
- Made a few content tweaks across the site: added Ko-Fi to the services page, updated the projects page to note The Planetarium’s closure, and adjusted the recent writing and newsletter signup links.
- Applied a minor security-related dependency update in the lockfile.

---

## davorg.github.io

- Added a small new “last10” item, with a minor accompanying update to the README.
- The month’s work was very limited in scope, with just a tiny documentation tweak alongside the new content.

---

## dmp

- Added a set of legacy DOCX files under `old-docx/`, covering the front matter, appendices and chapters 1–12.
- This appears to be a small content-only addition, with no code, build, test or configuration changes.

---

## films

- December’s work was very small and limited to updating `watchlist.json` with a few more watched films.
- There were no visible changes to code, tests, build, deployment, or documentation.
- Overall, this looks like routine data maintenance rather than feature or bug-fix work.

---

## gitme

- Prepared a 1.0.0 release, introducing a native `git find` subcommand and adding the new `git-find` script, manual page and shell completion updates.
- Expanded the README and changelog substantially to reflect the new command and release, including links to the code and a corrected changelog link.
- Added automated test coverage for the new functionality and updated the GitHub Actions workflow accordingly.
- Made a small amount of housekeeping to support the release, including `.gitignore` and documentation/manpage refreshes.

---

## health-connect-cli

- Added an initial `sync-health-connect` script to automate syncing Health Connect data.
- Updated the script to default to `Health Connect.zip` and support a `HEALTH_CONNECT_SOURCE` override, making the input path more flexible.
- Expanded the README with setup guidance for Health Connect export and an initial SQLite query example.
- Documented the default backup path and how to override the folder location.

---

## last-live

- The month was dominated by dependency maintenance: several patch and minor updates landed for the build and test toolchain, including Vite, ESLint, Playwright, React types, and `@vitejs/plugin-react`.
- Runtime libraries were also refreshed, notably `chart.js` and `react-chartjs-2`; the latter was upgraded from 5.x to 6.x, which is the most significant change in the month.
- The deployment workflow was tweaked to use newer GitHub Actions versions (`actions/setup-node` and `actions/upload-pages-artifact`).
- Playwright configuration was adjusted so preview servers can run concurrently/ in parallel, improving test execution.

---

## last-live/node_modules/.cache/gh-pages

- The month was mostly routine dependency maintenance, with several small patch and minor upgrades across the build, test and runtime toolchain, including Vite, ESLint, Playwright, Chart.js and React Chart.js.
- The deployment workflow was updated to use newer GitHub Actions versions, notably `actions/setup-node` and `actions/upload-pages-artifact`.
- Playwright configuration was adjusted so preview servers can run concurrently/ in parallel, which should help with test execution.
- There was also a small runtime dependency bump for `react-chartjs-2` from 5.x to 6.x, alongside the associated lockfile updates.

---

## last10

- Launched the Last 10 web app, with the initial UI, core playback/poster logic, Last.fm integration, local serving setup, and a first set of tests.
- Added social sharing support, including Open Graph metadata and a generated preview image for link sharing.
- Added Google Analytics 4 tracking and adjusted the styling of the creator credit.
- Documentation was expanded substantially in the README to cover the new app and setup; overall, the month’s work was mainly new feature and setup work rather than small fixes.

---

## links

- Reworked the main links listing so newsletters and group links are both surfaced earlier, grouped by reader interest.
- Updated the site data in `links.json` to support the new ordering and presentation.
- This appears to be a small, focused content/layout change rather than a broader feature or build update.

---

## literatureon.tv

- Added Amazon book and home-video listings across a very large number of actor pages, with the underlying database updated to support the new data.
- Regenerated a substantial amount of site documentation/output under `docs/actors/`, so this month’s work was mainly content and data expansion rather than code changes.
- A smaller set of existing actor pages were adjusted as part of the refresh, suggesting some listing or formatting updates alongside the new entries.

---

## melody

- Added PostgreSQL support, including a transactional MariaDB migration path, new database helpers, updated schema/result code, and a substantial set of database and migration tests.
- Introduced shared Basic authentication and origin checks to harden the app, with corresponding security tests and updates to the production configuration and views.
- Prepared container and deployment tooling for a PostgreSQL-only Melody image and private Cloud Run use, including build, test and deploy scripts plus related documentation updates.
- Tightened TLS test isolation by separating fixture OpenSSL configuration from runner defaults.
- Expanded and revised the project documentation around architecture, development workflow, PostgreSQL migration, deployment, and known issues; overall this was a fairly large month of infrastructure and platform work.

---

## minimal-improvements

- Added a series of user-facing theme features: configurable footer notices, AdSense and social sharing widgets, browser icons/manifest/theme colour settings, sidebar current-page highlighting, optional previous/next links, collection filtering by author, and a homepage archive link for unpaginated pages.
- Introduced and then refined the site Sass extension points, including a new namespace for custom styles and support for loading site rules after the skin and theme; also refreshed the branding and compatibility layer for the Minimal Improvements fork.
- Carried out release preparation and version bumps through to v1.0.0, with corresponding updates to the changelog, README, package metadata and documentation.
- Updated the docs substantially to match the new configuration and layout options, alongside a few small maintenance fixes to the documentation site and build setup.

---

## modern-css-daily

- Added a full run of daily CSS articles for 1–20 December, with each post updating the covered-features index as the series progressed.
- Made a small site migration to Minimal Improvements, including updates to the configuration and archive/index pages.
- Added maintenance documentation for the project in the repository docs.
- Overall, December’s work was mostly content publication plus a modest amount of site housekeeping and documentation.

---

## myshows

- Added support for UUID calendar feeds for confirmed regional episode drops, with corresponding updates to the dashboard, maintenance and production code, plus substantial new test coverage.
- Changed calendar handling to prefer local release dates, falling back to a worldwide calendar where needed; this also required updates to the README and related documentation.
- Refreshed sourced production information several times during the month, keeping the status data up to date.
- Trakt viewing progress was refreshed repeatedly throughout December, with only small data-only changes each time.

---

## nonprophet

- Published a steady run of prophecies 90–97 and 99–103, with the usual updates to the claim pages, publication data and status tracking.
- Prepared and reviewed two larger batches of claims, 101–105 and 106–110, adding the associated editorial records, review prompts, raw review notes, production metrics and social assets.
- Added another batch for claims 111–115 and 116–125, alongside further editorial audits and updates to the NT connections data.
- Made a few small data/configuration adjustments to the publication and social metadata files as the month progressed.

---

## oneirinamusic

- Added two new release entries for **Winter Light** and **For Old Time’s Sake**, including associated artwork assets and song/release metadata.
- Added a YouTube entry for **Winter Light**, extending the release/song data.
- Introduced a basic **.gitignore**.
- Added substantial project documentation covering the site architecture and contributor workflow in **README.md** and **AGENTS.md**.

---

## pantone

- Added support for a much broader set of year and event pages, with generated `index.html` files for 2000–2027 and a few event-specific pages, alongside matching social preview images.
- Introduced a new JavaScript front-end script and a Python helper for generating social assets, plus the required font files and licence text.
- Updated the main site index and README to reflect the new structure and asset generation approach.
- Made a very small follow-up content fix and added the 2027 entry.

---

## perl-ads

- Small maintenance change to the generated JSON documentation: `docs/perl-ads.json` was canonicalised, with keys sorted and arrays ordered by `.description`.
- No functional code changes, bug fixes, or new features are shown in this month’s log.

---

## perl-tips

- Added a steady run of daily Perl tip posts throughout December, covering features such as package blocks, automatic character names, C3 method resolution, unitcheck blocks, `fc`, Unicode eval, `evalbytes`, current sub, bitwise operators, `isa`, nondestructive substitution, extended regex, `autodie`, `parent`, regex branch reset, overloading, regex skip/fail, match context and `universal->does`.
- Extended the topic queue with 23 reviewed Perl features and updated the topic catalogue and related examples to match.
- Improved link handling in the generated documentation by percent-encoding documentation URLs and fragments, including the branch-reset topic.
- Made small supporting changes to the generator, README and tests, with extra checks added for existing posts and catalogue output.

---

## perlhacks.com

- The site saw a broad round of content clean-up and formatting fixes across older posts, including typo corrections, removal of odd characters, and converting some posts from Markdown-style content to proper HTML.
- Several existing articles were substantially tidied or expanded, notably the “Data Munging Perl”, “Beginners Perl Tutorial”, and “TwittElection” posts, with one post also having a large amount of cruft removed.
- The About and talks pages were updated: the About page was converted to Markdown and revised, while the talks section was removed from the site navigation because the talks now live elsewhere.
- There were a few small site-wide fixes and enhancements, including a broken image fix, a corrected link, updated advert handling, and a new PDF added for the “Data Munging Perl” article.

---

## perlschool-sales

- Added support for updated Amazon KDP exports, including refreshed royalty/payment reports, Kindle+ labels, delivered pre-orders, and more robust handling of revised or duplicate payout data.
- Improved bank import handling for Wise statements and transaction-history receipts, preserving original timestamps and evidence while matching transfers more reliably across different export formats.
- Updated allocation logic so reviewed Amazon payout matches are retained and reused in later calculations, with protections against stale or competing claims.
- Recorded the November/December production catch-up and brought the operating notes, README and monthly instructions up to date; these were mostly documentation and process updates.
- Kept new LeanPub exports containing buyer emails out of Git, and added reviewed Monzo/Wise payment evidence needed for the month’s reconciliation work.

---

## pixie

- Added a new 2026 article entry and made a couple of small fixes to the homepage, including a typo correction and a templating tweak.
- Expanded the site content with documentation updates, including a substantial new README and an AGENTS guide, plus a small configuration addition.
- Added Christmas-related content: a new Christmas page, supporting text in the README and index, and an image for the page.
- Made a small layout/content adjustment by reordering the homepage page content.

---

## planetdavorg

- Added a short note to the README stating that the repository has been archived.
- This was a very small documentation-only change, with no code, build, or test updates.

---

## planetperl

- Updated site and project URLs in the main documentation and configuration files, including the README, architecture notes, homepage template and `perlanetrc`.
- Changed the site’s CNAME to `planet.perlhacks.com`, reflecting the new hosting/domain setup.
- Added the Perl Advent Calendar 2026 feed to `perlanetrc`.
- Overall, December’s work was small and mostly configuration/documentation housekeeping rather than feature development.

---

## standup

- Updated the Ruby version pin used by GitHub Actions and local tooling, keeping the project aligned with the current runner environment.
- Switched the site to the Minimal Improvements theme, with a small corresponding configuration tidy-up.
- Overall, December’s work was quite small and focused on maintenance and build/configuration alignment rather than feature changes.

---

## succession

- The month was dominated by automated database refreshes from the audit workflow, with the SQLite data dump updated repeatedly throughout December.
- There was one manual data update to record the death of Pamela Hicks, alongside the corresponding database dump change.
- The release version was incremented at the end of the month.
- There was a small maintenance update to the GitHub Actions Perl setup dependency used by the workflow files.

---

## theplanetarium

- Updated the public site for the retirement announcement, including a substantial rewrite of the homepage content and a new “make me an offer” section.
- Added Open Graph metadata and a large social preview image so the announcement shares more cleanly on social platforms.
- Removed unused AdSense code and made a small typo fix in the site copy.
- Overall, December’s work was small and focused on presentation, messaging and shareability rather than core application changes.

---

## wargs

- Added documentation covering the December 2026 WARGS domain, hosting and certificate checks.
- Updated the README with the new operational details; this was a small, documentation-only change.

---

## websiteguide

- Switched the site to use the **Minimal Improvements** remote theme, with corresponding configuration and asset clean-up across the layout, Sass and navigation files.
- Upgraded the theme to **Minimal Improvements v0.6.2**, which removed a number of now-unneeded custom overrides and simplified the stylesheet setup.
- Added documentation on how to maintain the website guide, including a new `AGENTS.md` and expanded notes in the README.
- Overall, December’s work was fairly small and focused mainly on theme migration, configuration tidying and documentation.

---

## wp2jekyll

- Added a standalone `audit-media` script for checking built-site media, along with the small dependency and README updates needed to document it.
- Improved scaffold defaults so generated sites now include reading time and related posts, and later added more useful blog defaults for v1.0.0 theme scaffolds.
- Made a few release-preparation updates, including version bumps and changelog entries for v0.3.0 and v0.4.0.
- Added tests for the scaffold behaviour, so the new defaults are covered.

---

