## claphamshopfronts

- Added JSON-LD structured data across the site, covering the project, premises and photographs, with shared metadata for repeated images and documentation of the mapping.
- Added SEO metadata generation, including canonical, OpenGraph and Twitter tags, while moving URL, slug and photo/date logic into domain methods and roles.
- Introduced a shared Template Toolkit wrapper for all pages, plus a fuller homepage/gallery layout and a modal carousel for unit photographs.
- Expanded the photo archive and gallery content, including new ingested photographs, shared-photo handling, and updated static pages and styles.
- Added build, regeneration and CI support: repeatable DBIC schema regeneration, a project check script, GitHub Actions, and broader regression tests.

---

## cool-stuff

- October was mostly content updates: a steady stream of new “cool site” entries were added to `docs/_data/coolstuff.yml` throughout the month.
- The site recommendation workflow was changed to use GPT-6 Luna, with a small accompanying update to the fetch script and agent guidance.
- Repository guidance for AI agents was added in `AGENTS.md`, and the FutureMe date was restored in the site data.
- A Perl implementation was kept as the source of truth by removing the Python `bin/fetch_cool_site.py` script.

---

## cpan/Ogg-Vorbis-Header

- Fixed a C-level bug in the module that had been exposed by a newer GCC release; this also involved a small adjustment to the bundled test Ogg file.
- Updated the distribution metadata to remove the old `@cpan.org` email address from both the module and `Makefile.PL`.
- Restored the `t/test.ogg.bak` file after it had been removed, suggesting a brief correction to the test data set.
- Bumped the release to version 0.12 and added a short entry to `Changes`; overall, the month’s work was small and focused on maintenance and compatibility fixes.

---

## cpan/perlanet

- Updated the GitHub Actions Perl setup action from 1.44.0 to 1.44.2 in the test workflow.
- This was a very small maintenance change, with no application code, documentation, or test suite changes beyond the workflow dependency bump.

---

## cpan/qmail-queuehandler

- Updated the release metadata for a new version, including the changelog.
- Made a small code change in `QMail::QueueHandler` as part of that release.
- Updated the `qmHandle` script to use a different email address.
- Overall, October’s work was very small and release-focused, with no broader feature or build changes.

---

## cpan/tie-hash-regex

- Small maintenance-only change: `Build.PL` was reformatted, with no functional changes indicated.
- No other code, test, documentation, or release-related work is shown in the October log.

---

## cpan/www-shorten

- Small maintenance change: replaced the author contact email in the distribution metadata, CLI script and Qurl module.
- No functional behaviour appears to have changed; this was a tidy-up of project contact details rather than a feature or bug-fix release.

---

## cpan/xml-feed

- Very small month overall: mainly maintenance work rather than feature development.
- Updated the GitHub Actions Perl setup action to a newer patch release.
- Removed the old `@cpan.org` email address from the distribution metadata and module documentation.
- Added a brief changelog entry to record the contact-details update.

---

## dashboard

- The biggest change was a substantial refactor of the core application: repository handling was split out into new native `Config` and `VCS::Repository` classes, with related updates across the app, distribution logic and tests.
- Several reliability fixes were made around metadata and repository lookups, including better handling of MetaCPAN flakiness, retry logic, preserving cached branch data on failure, and clearer failure reporting on the build/status pages.
- The Add/onboarding flow was expanded and documented, with support for distribution overrides, CI setup, browser-based author registration, and a more readable responsive layout.
- Badge generation and catalogue handling were tightened up, including per-distribution CI badge settings, safer badge parameter encoding, and validation of catalogue completeness.
- There was also a large amount of automated author data regeneration and snapshot refresh work, so some of the month’s changes were data-heavy rather than feature-heavy.

---

## dave.org.uk

- October was a quiet month of routine data refreshes only: weekly builds updated `docs/data/date.dat` and `docs/data/laststats.json` throughout the month.
- The changes were limited to regenerated statistics data, with no visible feature work, bug fixes, refactoring, or documentation changes beyond the updated data files.
- Overall, the month’s work appears small and maintenance-focused.

---

## davecross.co.uk

- Small content updates to the site, mainly around the contact page and the books page, including a typo fix and a tweak to the contact form text.
- Added a short list of the Badger authors in the books section.
- Updated indirect Ruby dependencies in the lockfile, including `rubyzip` and `json`.
- Overall, October’s work was fairly minor and mostly editorial, with a little dependency maintenance.

---

## dmp

- A substantial amount of editorial and content work was done across the book: chapters and front matter were revised for British spelling, punctuation, cross-references, headings, and updated chapter overviews, with several sections rewritten or moved.
- The publishing and print output were improved, including EPUB validation fixes, better spellchecking support, updated metadata/licensing, and print CSS changes so figures stay with captions and code blocks can break across pages.
- Example code and supporting tooling were tightened up: listings were linked back to their source files, example bugs were fixed, and the run/lint/check scripts were expanded to catch more issues and support cleaner builds.
- New or revised material was added in places, notably a new “About the Book” section, a Unicode-focused chapter section, and updated examples for topics such as RSS, scraping, and git-history analysis.
- Overall, October’s work was fairly broad but mostly incremental rather than a single large feature release.

---

## films

- October’s work was very small and entirely limited to `watchlist.json`; there were no code, build, test, or deployment changes.
- The watchlist was updated several times with new film entries and a few minor corrections to existing entries.
- One entry was amended after being seen, and another was tweaked for a typo/wording fix.
- Overall, this looks like routine content maintenance rather than any functional change.

---

## literatureon.tv

- Added two new GPT-6 Luna-powered generators: one for producing biographies and one for producing work synopses.
- The month’s work appears to be small and focused, with no other changes shown in the log.

---

## magnum-web

- Added a new Sybase page to the site.
- This was a very small change, with no other visible feature, build, test, or deployment work in the month’s log.

---

## mercurialalbums

- Added a new transactional command for recording prize winners, with accompanying tests and README updates.
- Featured the latest prize winner on the homepage and refreshed the related site pages for the 2026 winner, including artist, album and year pages.
- Updated the site generation to use GPT-6 Luna for text generation.
- Expanded the documentation substantially with repository architecture and maintenance notes.
- Removed an erroneous database file; overall, the month’s changes were fairly focused rather than broad.

---

## minimal-improvements

- Small maintenance update focused on fixing issue #5538.
- Updated the page styling in `_sass/minimal-mistakes/_page.scss`.
- Added a changelog entry and refreshed the history documentation to reflect the fix.

---

## modern-css-daily

- October was dominated by a steady run of daily content additions: a new CSS feature post was published almost every day, covering topics such as `corner-shape`, `background-blend-mode`, `scroll-marker`, `anchor-size`, `picture-in-picture` and `font-language-override`.
- Each post update also refreshed `data/covered-features.json`, so the project’s feature coverage tracking was kept in step with the new articles.
- There were no obvious bug fixes, refactors, tests, or deployment/build changes in the log; this month’s work was mainly content production and metadata updates.

---

## nonprophet

- The month was dominated by publishing a steady run of prophecy entries, with daily updates to the publication data and claim pages from prophecy-032 through prophecy-055.
- Two larger preparation batches were added for claims 041–045 and 046–050, and then 051–055, each bringing new editorial records, review prompts, review notes, social carousel data, and rendered image assets.
- Supporting editorial data was updated alongside those batches, including audit notes, production metrics, and small adjustments to the NT connections, captions, and plain-language social content.
- Overall, the changes were mostly content and publication workflow updates rather than code changes, and they appear to have been fairly routine.

---

## perl-ads

- Added two new items to the Perl Ads dataset: the Perl IDE survey 2026 and “The Underbar, episode 11”.
- Performed a small amount of JSON housekeeping in `docs/perl-ads.json`, including canonicalising the file by sorting keys and ordering entries by description.
- Removed a few redundant lines from the JSON as part of that clean-up.

---

## perl-tips

- October was dominated by content generation: a new daily Perl tip was added on most days, with each post updating the covered-features tracking data.
- There was a substantial site redesign on 22 October, replacing Minimal Mistakes with a custom editorial layout and revising the header, footer, archive, home and single-page templates, plus the main CSS.
- The project also gained a reusable GitHub Pages deployment workflow and related build/configuration updates, alongside documentation for the new design and deployment setup.
- Earlier in the month, the tip-generation pipeline was expanded and tightened up: the reviewed topic catalogue grew, inline code formatting was enforced, and the generator/sandbox code and tests were updated accordingly.
- Smaller follow-up changes included an About page, navigation and metadata tweaks, and a few minor link and formatting adjustments.

---

## perldotcom

- Fixed the footer site map markup so the list is valid HTML, moved the separators into CSS, and added a regression test; also tidied the project’s lint/config files so the new test and tooling run cleanly.
- Published a substantial new article, “Adventures in Real-time MIDI”, including supporting images and audio examples, followed by a smaller round of copy, title, and thumbnail fixes.
- Added a new article announcing DuckDuckGo’s $25,000 donation to TPRF, with accompanying artwork and links to related foundation and community work.
- Performed a few small maintenance updates: two patch-level dependency bumps for Prettier and the Perl setup action, plus minor edits to the MIDI article.

---

## perlschool

- Added plain-text SEO descriptions for book metadata, alongside broader documentation updates in the README.
- Fixed several site-generation issues: legacy redirect pages now resolve correctly, the sitemap is emitted as valid XML, and existing PNG cover fallbacks are used on book detail pages.
- Improved theming and presentation, including support for system dark mode, better logo readability, and clearer hero section contrast.
- Tightened build and runtime setup by declaring direct dependencies and updating CI to install the required Expat headers.
- Added or expanded tests around redirects, sitemap output, and metadata descriptions, so the changes are backed by automated checks.

---

## perlschool-sales

- Built out the new unified sales/royalties system, including a shared schema, migration tooling, reconciliation logic and a read-only reporting layer, with extensive new tests and documentation.
- Added import support for both Amazon and LeanPub, including safe previews, correction history, and handling for royalty and payment data.
- Completed the unified monthly processing workflow and cutover support, with new CLI commands for importing, reconciling, allocating payments, generating statements and reporting.
- Extended statement generation and reporting to cover more cases, including vendor names in filenames, improved LeanPub output, pooled settlements, author account history, running statements and dated attachment filenames.
- The month was substantial rather than small, with a lot of new functionality and supporting documentation; there was also a minor housekeeping change to ignore private PayPal transaction exports.

---

## perlwebbook

- Replaced the bundled jQuery copies in both applications with pinned jsDelivr assets, removing the vulnerable local files and updating the layout templates accordingly.
- Added substantial documentation covering the repository structure and the results of verification checks.
- Overall, October’s work was fairly small and focused on security hardening plus documentation rather than feature development.

---

## perlweekly2pod

- Switched the text generation step over to GPT-6 Luna, with a small corresponding code change.
- Overall, October’s work was very limited and focused on this single update; no other functional, documentation, test, or deployment changes are shown in the log.

---

## planetperl

- Added the LNATION blog to `perlanetrc`, expanding the configured feed list.
- This was a very small change set, with no other code, documentation, or test updates in the month’s log.

---

## positive-briefing

- Built out the project substantially, adding the core briefing generator, a static site, and accompanying documentation, then iterating on the generator to validate and atomically save Unicode briefings.
- Added new content and presentation features for the site: daily landscape photography, SEO metadata, social preview assets, favicon and touch icon support, robots/sitemap files, and production GA4 analytics.
- Introduced an Atom feed for each validated briefing, with supporting library code and tests, and later refreshed the generated feed content.
- Improved briefing generation behaviour so morning topics vary and the previous briefing is not repeated, with tests updated accordingly.
- Made a small amount of deployment and maintenance work, including scheduling daily briefing generation and Pages rebuilds, creating a CNAME, and fixing HTML in the published site.

---

## ps-pipeline/dmp

- A substantial amount of editorial and content work was done across the book: spelling and punctuation were normalised to British English, several chapters were proofread and tidied, and the copyright/front-matter wording was updated.
- The example code and accompanying prose were brought back into line in several places, including fixes to broken or outdated listings, refreshed chapter examples, and replacement of some stale or dead material with more relevant content.
- Build and quality checks were improved with new `run-examples`, `check-listings` and spellcheck support, plus `make check` integration and documentation for these checks.
- There was also some deployment/configuration housekeeping: line endings were normalised for the example files, manifests were updated, and publishing-related files were adjusted.
- Overall, October’s changes were fairly broad but mostly incremental maintenance rather than a single large feature.

---

## ps-pipeline/manuscript-design-patterns-in-modern-perl

- Added substantial build documentation in `doc/BUILDING.md`, covering how to work with the book-building process and related publishing utilities.
- Fixed the `make-book` workflow configuration in `.github/workflows/make-book.yml`, with a small cleanup to the existing setup.
- Overall, this was a small month of mostly build and documentation work rather than content or feature changes.

---

## psc

- Added a small batch of meeting entries to `docs/psc.json`, including items for #238 and #240, plus one missing meeting.
- The month’s work appears to have been limited to documentation/data updates, with no code, build, test, or deployment changes visible in the log.
- Overall, October’s changes were small and focused on keeping the meeting record up to date.

---

## readabooker

- Added support for blurbs and bios, with the database updated to store the new content.
- Migrated text generation to GPT-6 Luna, with small accompanying updates to the book and person description scripts and the codebase notes.
- Overall, October’s work was quite small and focused mainly on expanding generated text output and updating the generation backend.

---

## succession

- Added a new print preview gallery at `/shop/prints`, with responsive imagery, a modal carousel, keyboard controls and sidebar promotion; the related print-designer documentation was expanded and the route was covered by new tests.
- Added a command-line exporter for unwatermarked prints, able to output SVG or 300 dpi PNG, write to file or stdout, and use either birth or succession ordering; this was documented and tested.
- Improved succession and date handling with fixes for canonical-date rules, explicit date requirements in model queries, and a notice when recorded succession history is incomplete; several regressions were added around these edge cases.
- Made smaller UI and routing tweaks, including accepting a trailing slash on the print gallery route, adding a missing horizontal rule in the welcome widget, and correcting historical names.
- There was also some configuration and deployment-related work around MCP/OpenAI plugin files, cache-busting for CSS/JavaScript assets, and a Dependabot update; the database dump was refreshed repeatedly by the audit workflow throughout the month.

---

## talks

- Enlarged the site header and added a live archive statistics subtitle, with the generated pages refreshed to show the current presentation, talk and year-span counts.
- Updated the site-wide templates and generated output to support the new header layout, including wrapping the title naturally and handling empty or single-year archives.
- Fixed a dark-mode styling issue that had left text looking washed out by tightening the colour rules across the site’s generated pages and shared stylesheets.
- Restored explicit header centring and versioned stylesheet URLs, with corresponding updates to the page templates and regenerated site output.
- The month’s work was mostly presentation and styling maintenance rather than new content features.

---

## trakt2feed

- Switched the feed generation to use Trakt’s public episode history directly, producing an episode-only Atom feed rather than relying on the previous OAuth-based setup.
- Added a new history-fetching script and updated the feed generator accordingly; this was a fairly substantial refactor of the core workflow.
- Restored and simplified the scheduled GitHub Pages deployment so the feed can be generated automatically without OAuth.
- Updated the README to document the new setup and deployment process, and added a link to the output.
- Made a few small supporting changes to project configuration, including HTTP/HTTPS-related dependency updates, a simple website workflow tweak, GA4, and Dependabot config.

---

