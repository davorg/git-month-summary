## alice-sowman

- Made a few small fixes to the site’s main page, with minor edits to `index.html`.
- Adjusted the Amazon link to prefer the paperback version.
- Overall, July’s work was very small and limited to tidy-up and link/content corrections rather than larger feature or infrastructure changes.

---

## artist-site

- Built out the core site generator and content model, adding the main Perl modules and templates needed to render the artist site, releases and songs.
- Added the initial styling and build support, including the site CSS, build script updates and dependency changes needed to support the new structure.
- Introduced a substantial test suite with fixtures and sample assets to cover building, layout, pages, releases, songs and validation.
- Added deployment and release automation: a Dockerfile, container publishing to Docker Hub, and a CI workflow for automated testing.
- Made a few small housekeeping updates, including README additions and a `.gitignore` fix.

---

## austenpunk

- Added a queue extension script and related workflow updates, making it easier to add upcoming books automatically; also introduced JSON output for checking upcoming books and documented the style guide.
- Added a large batch of new book entries to the queue, with frequent automated updates to `_data/books.yml` throughout the month.
- Added many new cover images and an image-generation script, so the project can now produce and store more Austenpunk covers.
- Made a series of small site and workflow tweaks, including footer/layout changes, a TikTok link, a voice ID configuration change, and a brief pause to the publishing workflows at month end.
- Fixed a UTF-8/JSON decoding issue in `bin/extend_queue`; this was a targeted bug fix rather than a broad refactor.

---

## balham.org

- Added a new “For sale” link in the site footer, with matching CSS to style it.
- Made a series of small CSS adjustments in `main.scss`, including a slightly larger tidy-up to improve the layout/styling.
- Overall, July’s work was minor and focused almost entirely on front-end presentation tweaks rather than new functionality or wider structural changes.

---

## claphamtechpress

- Added a set of book/portfolio pages and the supporting site generation work, including redirects for `/books/` and a new books index page.
- Refactored the page templates quite heavily, pulling shared chrome into a wrapper template and simplifying the main page and book templates.
- Added structured data support, first with JSON-LD and then by introducing reusable roles for SEO tags and JSON-LD generation.
- Tidied the database layer and schema setup, including switching to Moo-based schema classes, regenerating result classes, and removing unused Amazon sale/site tables.
- A few small fixes and clean-ups were made along the way, including typo and error-string corrections and some minor documentation/output updates.

---

## cpan/app-blurfill

- Split the web application out into a separate distribution, removing the PSGI entry point, web module, web test, and most of the Docker/web deployment material from this repository.
- Tidied the remaining packaging and documentation to match the slimmer scope, including updates to the manifest, Makefile.PL, README, and Docker notes.
- Made a small follow-up change to the core module and CLI, alongside release notes for the new 0.1.0 release.

---

## cpan/app-blurfill-web

- Split `App::BlurFill::Web` out into its own distribution, adding the module, PSGI entry point, packaging files and a basic test suite.
- Added Docker support and deployment tooling, including Dockerfiles, compose/build scripts and documentation for running the web app in containers.
- Set up GitHub Actions for both Perl testing and Docker image publishing, alongside Dependabot configuration.
- Updated the README and changelog, and made a small follow-up release tidy-up in the packaging and docs.

---

## cpan/app-httpthis

- Added several small feature and behaviour tweaks to the `http_this` tool, including `--version`, `--wsl`, `--all`/`--promiscuous`, and improved handling of the `host` setting, with the default now falling back to `localhost` when unset.
- Expanded and adjusted tests around default host and networking behaviour, alongside a small fix for the executable permission on `bin/http_this`.
- Refined the GitHub Actions workflows, including updates to the Perl testing workflow and a new static site workflow with a few follow-up corrections.
- Updated project documentation and release material: the README was rewritten in Markdown, the changelog was moved to `Changes.md` in Keep A Changelog style, and `BONJIUR.md` was added to the distribution.

---

## cpan/moox-role-json_ld

- Released version 2.1.1, a small maintenance update.
- Added a missing dependency to the build configuration.
- Made a minor code adjustment in both `MooX::JSON_LD` and `MooX::Role::JSON_LD` to reflect the dependency change.
- Updated the changelog/documentation accordingly.

---

## cpan/moox-role-seotags

- Added support for more SEO tags, including a new `core_tags()` feature and documentation for tag groups.
- Fixed several bugs in the role implementation, including creation of the `_html` attribute, the correct author method call, and a few edge cases around tag handling.
- Expanded and tightened the test suite, with new edge-case coverage and improved object/regex checks; one test helper was also renamed for clarity.
- Prepared and released versions 1.1.1 and 1.2.1, with the July work overall being a mix of feature additions, bug fixes and test maintenance.

---

## cpan/plack-app-directoryindex

- Released version 0.2.4.
- Made a small code update in `Plack::App::DirectoryIndex`, alongside a minor documentation/changelog refresh in `Changes.md`.
- Overall, July’s work was very small and looked like a routine release rather than a feature or bug-fix cycle.

---

## cpan/xml-feed

- Very small month overall, with only minor documentation and text clean-up work.
- Updated the changelog to record recent changes.
- Fixed a small typo in the module POD documentation.

---

## dashboard

- July’s work was very small and entirely automated: the only changes were a series of one-line updates to `repo_def_branch.json`.
- There were no visible feature additions, bug fixes, refactors, tests, or documentation changes in the log.
- The repeated updates suggest routine maintenance of repository metadata or branch definition data rather than user-facing development work.

---

## dave.org.uk

- Added a new standup.co.uk feed to the writing section of the site.
- Updated the generated site data twice during the month, refreshing the date marker and statistics JSON.
- Overall, July’s changes were small and mostly limited to content updates and routine data rebuilds.

---

## davecross.co.uk

- Added a new VCF/contact download page and supporting `contact.vcf` file, alongside some related updates to the personal “me” page.
- Introduced a QR-code based contact option, with several follow-up tweaks to the page styling and link handling; this looks like a small feature area that was iterated on quite a bit.
- Updated the newsletter signup to use a vanity URL.
- Made a few small content clean-ups on the “me” page, including removing Mastodon and tidying duplicate/header/link issues.
- Bumped the indirect `concurrent-ruby` dependency via Dependabot.

---

## davorg.github.io

- Added an attempt to introduce GA4 tracking, with a new Google Analytics include and a small configuration change.
- Corrected the analytics snippet filename, suggesting a follow-up fix to the tracking setup.
- Updated links in the README; this was a small documentation tidy-up rather than a broader content change.

---

## design-patterns-in-modern-perl

- Updated the book’s cover assets and metadata, including replacing the cover image and pointing the metadata at the correct cover.
- Fixed a small typo in the README relating to White Camel.
- Overall, July’s changes were very small and limited to minor documentation and asset corrections.

---

## drwho-newsfeed

- Fixed the Doctor Who scraper selectors, with substantial changes to the feed code and new tests to cover the updated behaviour.
- Made a small package configuration change alongside the scraper work.
- Updated the GitHub Actions workflow to use a newer `actions/checkout` patch release.
- Overall, July’s work was fairly small and focused mainly on keeping the scraper and build setup working.

---

## feeds

- Added a new `/url/:url` route, with accompanying tests, to support URL-based feed handling.
- Fixed an encoding bug in the feed code and adjusted the related route tests.
- Tightened the build and deployment process so deployment only happens when CI passes.
- Updated the deployment notes to reflect the new CI-gated release flow; overall, the month’s changes were fairly small and focused.

---

## films

- Small month overall: the only changes were updates to `watchlist.json`.
- Added a new film entry.
- Updated the watchlist after seeing *Supergirl*, including adding *Karla and the Sun*.

---

## modern-css-daily

- Added a daily CSS post almost every day in July, covering features such as `:focus-within`, `:has()`, scroll snap, `accent-color`, `layer`, motion preferences, and overscroll behaviour.
- Kept the site’s covered-features data in sync throughout the month as each new topic was published.
- The work appears to be mostly content additions rather than structural changes; there is no sign of major refactoring, build, or deployment work in the log.
- Overall, July was a steady run of small, regular updates rather than a month of large changes.

---

## oneirinamusic

- Reworked the site content for a new version of the project, adding a substantial set of song, release and artist data, along with new artwork assets for the catalogue.
- Added a site build/publish GitHub Actions workflow, suggesting deployment and publishing were brought into the repository’s automated process.
- Removed the old site files and styling from `docs/`, indicating a transition away from the previous static site structure.
- Made a couple of small content updates and typo fixes, including adding “South of the River” and “Sunday in the Square Mile” to the relevant data.

---

## perl-ads

- Added and refined privacy-related content on the site, with two updates to the privacy policy and a small set of further privacy tweaks.
- Improved the ads data and script: removed a duplicate entry, promoted the paperback edition of *Design Patterns in Modern Perl*, and started normalising the hostname used for `utm_content`.
- Tidied the site metadata by adding missing Open Graph tags to the main and privacy pages.
- Kept the JSON data canonicalised and sorted, with a small amount of automated reformatting.
- Updated GitHub Actions configuration, including adding Dependabot setup and bumping `actions/checkout` and `actions/setup-node` in the workflows.

---

## perlschool

- Added support for book ISBN/ASIN details on the book page, including a new “Paperback available” button and a link to ISBN Search.
- Updated the FAQ and related book data to reflect physical books more clearly, including renaming the `asin` field and switching “Design Patterns” to the paperback ASIN.
- Fixed Open Graph image handling, including the main OG image link and the per-book OG images used for sharing.
- Replaced the “Design Patterns” cover artwork with a new cover image.
- Overall, these were fairly small, focused content and presentation updates rather than major feature work.

---

## planetdavorg

- Added a new standup feed to the site configuration, updating the feed list and related Perlanet settings.
- Reworked the README formatting for clarity and readability.
- Overall, July’s changes were small and focused, with one new feed and a documentation tidy-up.

---

## psc

- Added three new entries to the project documentation/data set in `docs/psc.json` (#231–#233); these were small, incremental content updates.
- Made a minor documentation tweak in `docs/index.html` as part of the 5.44.0 release.
- Overall, July’s work was quite small and focused mainly on keeping the documentation content up to date.

---

## reader

- Added shareable article URLs, including validation of shared links, and later a link back to the original article beneath the article body.
- Refactored the front end by splitting inline CSS and JavaScript out into separate `style.css` and `script.js` files, with accompanying README updates.
- Improved the page layout and presentation with a sticky footer, a reordered page flow, and a small HTML reformat/title tweak.
- Added GA4 tracking to the site.
- Documentation was expanded with a README and demo link; overall the month’s changes were fairly small and focused on incremental polish.

---

## royalrels

- Added a new `README.md` with a short project description and a link to the live site, improving the repository’s documentation.
- Filled in missing Anglo-Saxon and Viking monarch entries in `monarchs.csv`, which looks like a small data correction rather than a broad feature change.
- There was also a large `docs/data.js` rewrite associated with that data update, but it was later reverted, so it does not appear to have left a lasting change.
- Overall, July’s work was quite small and focused mainly on documentation plus a targeted data fix.

---

## standup

- Set up the site for GitHub Pages/Jekyll deployment, including workflow, Ruby/Gemfile configuration and a refreshed lockfile.
- Added and reorganised core site content and navigation: About, Archive, Contact, team/writer pages, a README, and Edinburgh 2026 preparation pages.
- Made a number of homepage and navigation tweaks, plus small layout and styling adjustments such as avatar image handling.
- Added social links and redirect support, and corrected a few content pages and posts, including the Edinburgh Fringe preview article.

---

## succession

- July was dominated by automated database refreshes from the audit workflow; the SQLite database and SQL dump were updated repeatedly throughout the month.
- The changes appear to be data maintenance rather than application feature work, with no visible code, build, or documentation changes in the log.
- Overall, the month’s work was small in scope and largely routine, focused on keeping the bundled database dump in sync.

---

## websiteguide

- Added the workbook as a Substack subscriber benefit, including a downloadable PDF and new workbook download pages.
- Updated links and navigation to use vanity URLs for the newsletter and Website Guide book, with related paywall changes.
- Made a few small content fixes across the site, including broken section links and tweaks to the navigation and workbook pages.
- Triggered a fresh GitHub Pages build and made a theme fix near the end of the month.

---

