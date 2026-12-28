## actions-essentials

- Added a new `README.md` to the repository.
- Converted the book content into Markdown and split it into chapter files, creating a structured chapter-based source layout.
- Added the first edition PDF of the book.
- Overall, November’s work was substantial and focused on preparing the project’s core content and documentation rather than on bug fixes or code changes.

---

## api-proxy

- The proxy gained several functional improvements: support for a new LastFM API, loading API definitions from YAML, better handling of query parameters, upstream redirects and content encodings, and clearer error responses.
- Response handling was tightened so cached responses preserve headers, and upstream responses are now passed through more faithfully.
- The front end and documentation were refreshed, including replacing the default landing page with an API overview and updating the README, architecture notes and deployment guidance.
- Build and deployment work was substantial: Cloud Run container build/deploy workflows were added and then reworked so tests run separately from tag-based releases, with release/version tagging documented more clearly.
- There was also some test and configuration work, including cache expiry checks, isolating network-dependent route tests, and a few version bumps; overall the month was fairly busy rather than a small maintenance pass.

---

## claphamshopfronts

- Added a batch of new shopfront entries and photographs across Clapham, including four shopfront pages from earlier in the year and two more recent November additions.
- Expanded the site’s photo index and homepage listings to include the newly ingested images, with corresponding processed images and webp derivatives generated.
- Updated the underlying shopfront database and site data to reflect the new records and trading histories.
- Made small supporting documentation updates in `pics/README.md`; overall this month’s work was mainly content ingestion rather than code changes.

---

## claphamtechpress

- Released **DMP2**, with the site updated to reflect the new release.
- Made a small set of content and layout tweaks across the book pages and homepage, including minor template adjustments.
- Updated the project database file as part of the release process.
- Overall, the month’s work appears to have been very small and release-focused.

---

## cool-stuff

- Added three new entries to the `docs/_data/coolstuff.yml` data file, expanding the list of “cool stuff” on the site.
- The month’s work was very small and limited to content/data updates; there were no code changes, bug fixes, or build/configuration changes.

---

## cpan/app-laststats

- Added a simple website, with a new GitHub Actions workflow to build and publish static content.
- This was a small, focused change; no other functional code, tests, or documentation updates are shown in the log for the month.

---

## cpan/app-linksite

- Added configurable, opt-in UTM tracking for content links, including a default slugged `utm_content` value and supporting examples, documentation and tests.
- Improved rendering and metadata handling: nested templates now preserve relative paths, Open Graph and page description attributes are escaped, and apostrophe encodings are accepted more robustly across Template versions.
- Tightened the CLI and deployment setup by honouring file selection, rejecting invalid options, fixing the sample deployment branch and asset filters, and restricting Pages deployments to `main`.
- Strengthened packaging and CI for portability, with Windows-friendly subprocess handling, Strawberry Perl toolchains for Windows CI, cleaner CPAN metadata/prerequisite handling, and updates to source distribution contents.
- The month also included a small release-preparation pass for version 0.2.0 and documentation updates, including a new Linktree comparison and guidance on usage, architecture and workflows.

---

## cpan/davorg-cpan.github.io

- Very small month overall, with just two documentation-only changes.
- Added `App::LastStats` to the project index in `README.md`.
- Fixed a typo in `README.md`.

---

## cpan/perlanet

- Very small month overall: the only change was a patch-level update to the GitHub Actions Perl setup used by the test workflow.
- The CI configuration in `.github/workflows/perltest.yml` was refreshed from `shogo82148/actions-setup-perl` 1.44.2 to 1.44.5.
- No application code, documentation, or test suite changes were made.

---

## dave.org.uk

- November was a quiet month overall, with no code changes beyond routine data refreshes.
- The site’s generated statistics were updated weekly, with `docs/data/date.dat` and `docs/data/laststats.json` refreshed each time.
- There was also a manual data run at the end of the month, again updating the same generated documentation data.
- No new features, bug fixes, refactoring, tests, or build/configuration changes are evident in the log.

---

## davecross.co.uk

- Added Ko-Fi support to the site footer and corrected the Ko-Fi icon.
- Updated the books page to mark *DMP2* as released, with a small content tidy-up.
- Bumped the indirect `addressable` dependency from 2.9.0 to 2.9.1.
- Overall, November’s changes were small and mostly focused on site content and minor configuration updates.

---

## davorg-cpan.github.io

- Very small month overall, with only minor documentation updates in `README.md`.
- Added `App::LastStats` to the index.
- Fixed a typo in the README.
- Made a small additional README edit as part of a merge.

---

## dmp

- The month was dominated by publication preparation and release-day housekeeping: the production TODO was repeatedly updated, publication checklists were added, and the release-day announcement materials were drafted for blog, mailing lists, Reddit and social media.
- There was substantial EPUB and cover work, including fixing Kindle Previewer failures, reordering EPUB contents, embedding fonts, adding a proper front cover for the EPUB and digital PDF, and improving the paperback cover generation script and assets.
- The examples and supporting documentation were brought into line with the book text: many chapters and code samples were revised for accuracy and style, with README updates for the code downloads and workflow notes.
- CI and build tooling were improved, notably by adding GitHub Actions to run the examples across multiple Perl versions and by fixing the workflow so the bundled scripts use the matrix Perl rather than the runner’s system Perl.
- Tests and checks were tightened up, with EPUBCheck, spellcheck, proof checks and example-listing synchronisation all recorded or automated; these changes were mostly small but collectively important.

---

## drwho-newsfeed

- Made a small but useful change to feed generation so it no longer waits for network idle, which should improve reliability and avoid unnecessary delays.
- Updated the feed-generation tests alongside the code change to cover the new behaviour.
- No other substantive development work is shown in the November log.

---

## last-live

- The app was substantially refactored to separate API access, request state and UI components, with supporting changes to the top artists flow and image downloading.
- Search handling was tightened up: inputs are now validated and API requests are safely encoded, with the UI updated to explain failures more clearly.
- Browser and unit test coverage was expanded quite a lot, including mocked browser tests, storage behaviour, request handling, and API/config tests.
- Deployment and configuration work focused on supporting direct and keyless proxy API deployments, passing the Last.fm API key through the build, and gating Pages deployment on checks.
- Documentation was improved throughout, including clearer README guidance, versioning notes, and a new document describing the deployed proxy and its pass-through contract.

---

## last-live/node_modules/.cache/gh-pages

- Added a substantial refactor to split API access, request state and UI into separate components/hooks, making the app structure clearer and easier to maintain.
- Improved Last.fm search handling: inputs are now validated, requests are safely encoded, and the app keeps artist searches current while explaining API failures more clearly.
- Added support for direct and keyless proxy API deployments, alongside documentation for the deployed proxy and its pass-through contract.
- Strengthened the build and release setup with deployment gating, environment/configuration updates, and a refreshed toolchain/dependency set.
- Expanded automated coverage with new browser, storage and unit tests; these changes were fairly extensive rather than minor.

---

## links

- Small update to the link data, adding DMP2 to the books list.
- Adjusted the Substack entry so it is treated as a social media icon rather than a standard link.
- Updated the build/configuration to use v0.2.0 and to generate UTM parameters for links.

---

## mag-sol

- Very small change: the documentation site configuration was tweaked in `docs/_config.yml`.
- No functional code changes, tests, or feature work are shown in the November log.

---

## magnum-web

- Added a redirect for the Lisbon slides in the site configuration.
- This was a very small change, with no other code, documentation, or build updates in the month’s log.

---

## minimal-improvements

- Added support for historical WordPress comments, including a new renderer, provider registration, styling, and sample configuration/documentation updates.
- Rebranded the project from the upstream Minimal Mistakes theme to Minimal Improvements, with a new gem specification, updated package/version metadata, footer attribution, and related asset tweaks.
- Split out and preserved the upstream changelog while starting an independent project changelog, and updated the generated documentation to match.
- Modernised the CI and test setup by simplifying the GitHub Actions workflows and test configuration.
- Prepared the v0.2.0 release, with a small amount of release housekeeping and regenerated assets.

---

## modern-css-daily

- The month was dominated by a steady run of daily content updates: a new CSS post was added almost every day in November, covering features such as `pointer`, `prefers-reduced-data`, `text-orientation`, `highlight`, `mask-border`, `file-selector-button`, `hyphens`, `custom-media`, `print-color-adjust`, `animation-range`, `nth-child`, `caret-shape`, `image-rendering`, `box-shadow`, `backdrop`, `overflow`, `text-decoration` variants, `blank`, `update`, `rlh`, `random`, `tab-size`, `custom-media`, `print-color-adjust`, `state`, `line-break` and `font-feature-values`.
- Each post was accompanied by a small update to `data/covered-features.json`, indicating the site’s feature-tracking data was kept in sync throughout the month.
- There’s no sign of larger refactoring, build, deployment or test work in the log; the changes appear to be small and content-focused.

---

## myshows

- Added social sharing support for the dashboard, including Open Graph metadata and a branded preview image, and updated the dashboard documentation accordingly.
- Added GA4 visitor analytics to the site and made small related updates to the dashboard docs and tests.
- Improved production-status handling by making the status tests less dependent on changing news content.
- Re-enabled and scheduled the production refresh workflow in GitHub Actions.
- The rest of the month was dominated by routine data refreshes for Trakt viewing progress and sourced production information, with one small addition of new show research.

---

## nonprophet

- Published a steady run of new prophecies through the month, with claims 085–089 going live and claims 091–100 prepared for publication, alongside the associated editorial records, review prompts, social copy and publication data.
- Improved the site presentation by adding a logo to the header and homepage, with matching CSS and a small update to the site checks.
- Made broader on-page SEO and structured-data changes across the documentation site, including updates to claim layouts, SEO metadata and publication-copy generation.
- Stopped tracking rendered social images in the repository, which is a housekeeping change to reduce stored generated assets.

---

## perl-ads

- Added and updated several advert entries in `docs/perl-ads.json`, including a new batch of ads and a new “The Underbar, episode 12” entry.
- Made a few small content tweaks to the London Perl Workshop advert, including ending it.
- Kept the JSON documentation file in a canonical form, with sorted keys and entries ordered by description.
- Overall, this was a small month of mostly content updates rather than structural or code changes.

---

## perl-tips

- November was dominated by a steady run of daily content additions: a new Perl tip was published almost every day, covering topics such as regex features, Unicode boundaries, array/hash slices, and newer built-ins.
- Each post was accompanied by a small update to `data/covered-features.json`, suggesting the project’s feature coverage tracking was kept in sync as the archive grew.
- There were no obvious bug fixes, refactors, or build/configuration changes in the log; the month’s work appears to have been mainly content maintenance and expansion.

---

## perlblog

- Set up a new Jekyll-based blog starter for the London Perl Workshop, adding the site scaffolding, configuration, Gemfile, licence, basic pages and starter posts.
- Simplified the contributor and attendee onboarding guidance, with a new local development guide and a substantial rewrite of the README.
- Tweaked site configuration and tidied the starter posts as part of that documentation refresh.
- Added a short note recommending that blog feeds be shared through Planet Perl.

---

## perldotcom

- Very small month overall, with just two changes.
- Fixed a missing piece in a code example in `content/article/stupid-open---tricks.md`.
- Updated the development dependency `prettier` from 3.9.10 to 3.10.1, with the lockfile and package manifest adjusted accordingly.

---

## perlhacks.com

- Added featured images across a very large number of existing posts, alongside importing a batch of media assets into the site.
- Removed the local theme development dependency from the Ruby/Jekyll setup, simplifying the build/development configuration.
- The month’s work was mostly content and presentation focused rather than functional, with no obvious new site features beyond the image work.

---

## perlschool

- Added support for per-book errata: reviewed corrections are now stored in the catalogue, shown in a modal from each book’s Extras section, and can be submitted via a configurable Formspree-backed report form.
- Strengthened the build and deployment setup, including a hardened site build workflow, a honeypot on the errata form, and a release workflow plus SQL release artefact for *Data Munging with Perl, second edition*.
- Expanded the book content for DMP2 with listing improvements, updated book page copy, better highlights, and removal of the preview list form where it was no longer needed.
- Added supporting assets and project housekeeping: code archives and table of contents for DMP2, improved cover/OG images, a strategy document, database helper scripts, and a `.gitignore` update for VS Code.

---

## planetperl

- Added touch-friendly article controls, including Show/Hide and Next/Previous buttons, with keyboard shortcuts and correct navigation of visible articles on mobile; saved display preferences are now restored before rendering.
- Simplified the visibility toggle to a single consistent-width button, with both `h` and `s` keys toggling article visibility and hover styling limited to suitable pointers.
- Preserved image aspect ratios when fitting article content, which should improve display quality for embedded images.
- Added substantial documentation for the project architecture and development workflow, with a small README update.

---

## readabooker

- Added a new interactive `winner` command to record the Booker Prize winner, along with a dedicated test file.
- Updated the README with usage information for the new command.
- Also updated the bundled database with the 2026 winner entry.
- Overall, November’s work was small and focused on this single feature addition.

---

## succession

- November was dominated by automated database refreshes from the audit workflow; the SQLite database and SQL dump were updated repeatedly throughout the month.
- The changes appear to be routine data synchronisation rather than feature work, with no other code, documentation or test changes visible in the log.
- A few of the later updates were small, but overall the month was mainly maintenance of the stored data artefacts.

---

## talks

- Added the London Perl & Raku Workshop 2026 event, including its London venue, date and links into the existing workshop series and 2026 year pages.
- Recorded three confirmed London Perl Workshop 2026 talks, with abstracts, source links and updated programme metadata.
- Published slide pages for all three talks, including a new GitHub Pages tutorial and a new lightning-talk entry for Still Munging Data.
- Made small content updates to existing talk pages, including Perl blog template references and extra Data Munging book references.

---

## will-sowman

- Small documentation-only changes were made to `docs/index.html`.
- The site content was updated to add a new hobby and to expand the list of things Will is not interested in.
- No code, tests, build, deployment, or configuration work appears in the November log.

---

## wp2jekyll

- Added the initial `wp2jekyll` tool and supporting files, along with installation, usage and limitations documentation in the README.
- Introduced optional Jekyll site scaffolding that avoids overwriting existing files, with placeholder author details and commented GA4 configuration.
- Improved content conversion and metadata handling, including support for WordPress featured images in Jekyll front matter and safer treatment of taxonomy names.
- Added command-line help/version output, recorded the first releases in the changelog, and made a small fix to keep the shebang on the first line.

---

