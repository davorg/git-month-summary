## Plack

- Added a missing prerequisite, `HTTP::Status`, to both `Makefile.PL` and `cpanfile` so the distribution declares its dependency correctly.
- This was a very small maintenance change, with no other code, test, or documentation updates in the month.

---

## cd-example

- Added the initial version of the project, including the database schema, SQLite database, seed data, and the core Perl schema/result classes for artists, CDs and tracks.
- This month’s work was small and focused entirely on the first usable codebase rather than on bug fixes or refinements.

---

## cool-stuff

- January was a very small month of work, consisting entirely of additions to `docs/_data/coolstuff.yml`.
- The project’s curated site list was expanded steadily throughout the month, with a new entry added on most days.
- There were no visible bug fixes, refactors, tests, build changes or deployment updates in the log.

---

## cpan/app-aphra

- Added a small set of functional fixes around template processing and file handling, including UTF-8 handling, improved front matter parsing, clearer warnings, and correcting output path behaviour.
- Introduced logic to skip processing files that already exist in the output directory, with accompanying test coverage and fixture updates.
- Tightened packaging and build metadata: updated the MANIFEST, removed unused files, and adjusted Dockerfile/version and dependency requirements.
- Prepared and documented releases, including updates to `Changes.md` and version bumps for 0.2.5 and 0.2.8.

---

## cpan/app-httpthis

- Added a new `BONJOUR.md` document, providing a substantial new piece of project documentation.
- Tweaked the application’s configuration handling so command-line options now take precedence over the config file.
- Overall, January’s work was small and focused, with one documentation addition and a minor behaviour fix.

---

## cpan/template-provider-pandoc

- Fixed a bug in front matter handling so it is now stripped more thoroughly.
- Updated the module and changelog in preparation for the next release.
- Overall, January’s work was very small and focused on a narrow bug fix plus release housekeeping.

---

## dashboard

- January was a quiet month overall, with most activity coming from automated updates to `repo_def_branch.json` to keep the project metadata in sync.
- Added a new author entry for MIKKOI.
- Removed the obsolete Travis CI reference from `authors/SZABGAB.json`, reflecting that Travis is no longer in service.
- No substantial feature work, bug fixing, or test changes are evident from the log.

---

## dave.org.uk

- Updated the site’s 404 page JavaScript for GA4 tracking, with a small tidy-up to the script rather than a major change.
- Refreshed the generated data files used by the site on a weekly basis throughout the month, including `docs/data/date.dat` and `docs/data/laststats.json`.
- Overall, January was a light month focused mainly on routine data rebuilds and a minor analytics-related fix.

---

## davecross.co.uk

- Small documentation-only change in `docs/index.md`, adjusting a Markdown example to avoid a formatting gotcha.
- No code, tests, build, deployment, or configuration changes were made this month.

---

## daveknowslondon

- Reworked the site into a new static build under `docs/`, adding a new homepage, stylesheet, sunrise image and downloadable ZIP, while updating the README to match.
- Switched the GitHub Pages setup by moving the `CNAME` into `docs/`, then later removing it again; the deployment/configuration changes were small but deliberate.
- Removed a large amount of legacy front-end source and vendored assets, including the old landing page, SCSS, build tooling, Bootstrap, jQuery, Font Awesome and related files.
- Updated analytics on the old `index.html` for GA4.
- Brought indirect dependencies up to date via Dependabot, including `lodash` and `eazy-logger`.

---

## daves_cdn

- Added two new PDF documents to the repository: `idiomatic.pdf` and `toop.pdf`.
- This was a small content update, with no accompanying code, build, or configuration changes.

---

## drwho-newsfeed

- January’s work was very small: a single maintenance update to the GitHub Actions workflow.
- The build workflow was refreshed to use a newer patch release of `actions/checkout` (6.0.2), with no other functional changes.
- No application code, tests, documentation, or deployment logic appears to have changed this month.

---

## ge-petition

- The month was dominated by automated updates to the petition data and timestamps in the published documentation, with `docs/index.html` refreshed almost daily.
- There was one small workflow tweak to the GitHub Actions job that updates petition data, likely to keep the scheduled run working as intended.
- No substantive feature work, bug fixes, refactoring, or documentation changes beyond the generated data updates are evident in the log.

---

## gh-enable-discussions

- Added the initial project files: a new `gh-enable-discussions` script, licence, and README, so the repository now has a first working version and basic documentation.
- Added a GitHub Actions workflow for ShellCheck, then made a few small follow-up fixes to get the workflow configuration right.
- Moved the main script into `bin/gh-enable-discussions`, a small repository layout change to support the new structure.

---

## kadencekit

- The month was dominated by website and documentation work rather than core code changes: the site was moved into `docs/`, with GitHub Pages-related setup added or adjusted (`CNAME`, `.nojekyll`).
- The landing page was updated several times with marketing/content tweaks, including adding a GA4 tracking snippet and an explainer image.
- SEO and publishing improvements were added, notably a sitemap and canonical link.
- Overall, the changes were small and focused on polishing and deploying the project website.

---

## learn.davecross.co.uk

- Added the beginnings of a slides archive, including a new archive page and a batch of older slide decks in ODP/PDF form.
- Updated page layout and metadata handling, including improved Open Graph output for shared pages.
- Made a small documentation/content tweak on the home page, including a typo fix.
- Adjusted the GitHub Actions site build workflow with a version check and removal of a broken command.
- Overall, January’s work was a modest site update rather than a major feature release.

---

## links

- Added a new entry for **The Horsell Transmissions** to the links data.
- Updated the **“New”** section in `links.json`, with a small amount of reordering/editing.
- Overall, January’s changes were very small and limited to content updates in the links list.

---

## magnum-web

- Tidied up site navigation and legacy content by removing the old services page and adding several redirects, including for `/talks` and other moved pages.
- Updated the 404 page’s GA4 missing-pages detection logic.
- Made layout and styling changes to the site, including narrowing the main container and expanding the CSS source back out from its minified form.
- Overall, January’s work was fairly small and focused mainly on site maintenance, redirects, and presentation tweaks.

---

## minimal-improvements

- Small maintenance changes to the GitHub Actions workflow for handling bad pull requests.
- Simplified label handling so the `action-add-labels` step runs once for both labels.
- Updated the workflow runner from `ubuntu-latest` to `ubuntu-slim`, likely to align with GitHub’s newer runner option.
- No changes to the application code, tests, or documentation were made this month.

---

## modern-css-daily

- January was a steady content month: a new daily CSS post was added almost every day, covering topics such as `image-set()`, `scroll-timeline`, `accent-color`, `has()`, `layer`, `focus-within`, `motion()`, `intrinsic sizing`, `property`, and `scroll-snap-align`.
- `data/covered-features.json` was updated alongside each post to keep the feature coverage list in step with the published content.
- The work appears to be mostly routine content additions rather than larger refactors, bug fixes, or build changes.
- No separate documentation, test, deployment, or configuration work is evident from the log.

---

## perl-ads

- The month was mostly content updates to the ads catalogue, with several new entries added for Perl-related sites, groups and resources including Planet Perl, CPAN::Digger, Perl Weekly, Perl Mongers, blogs.perl.org, perl.com, and brian’s Perl School books.
- The main site copy was substantially rewritten and tidied up, with further small formatting and wording tweaks in `index.html`.
- The JavaScript gained UTM tracking for outgoing ad links, along with error handling for URL parsing, and the privacy policy was updated to reflect this.
- There was some housekeeping on the JSON data: repeated canonicalisation/sorting, removal of a duplicate entry, and a few minor fixes to descriptions and punctuation.

---

## perldotcom

- Improved article content and metadata across several posts, including the Perl Toolchain Summit 2026 announcement, the Fastmail donation article, and a Perl Unicode cookbook entry; these were mostly small editorial fixes, tag updates, and link corrections.
- Added and refined site presentation features for sponsors and ads, including a new Perl Ads sidebar widget and adjustments so ads and sponsor entries fit the layout better.
- Expanded the Fastmail donation coverage with logos, sponsor listing updates, featured image changes, and attribution details.
- Refactored `Local::Metadata` to support TOML front matter as well as JSON, while also tidying the module and switching file reads to `Path::Tiny`.
- Added repository guidance for AI-assisted work via `CLAUDE.md`; overall, January’s changes were fairly incremental rather than a major feature release.

---

## perlweekly

- Published and refined several weekly issue drafts and updates, including weeks 754, 755, 756 and 757, with corresponding refreshes to counts, stats, next issue pointers and related metadata files.
- Added and corrected event listings, including the next Paris.pm meetings and a Boston January cancellation with February set instead.
- Made a few content and site tweaks on the main page, including updating links and adding a Perl advert with its target and header inclusion.
- Updated author information and assets for contributors, including a new author entry and image for Daniel Mera, plus a LinkedIn URL fix.

---

## pics.davecross.co.uk

- Added a new “tour guide” image to the site’s documentation assets.
- Updated the image metadata to include the new file.
- This was a very small change overall, with no other functional work shown in the log.

---

## psc

- January’s work was very small and entirely documentation-focused: four additions were made to `docs/psc.json` for items #210 to #213.
- No code changes, bug fixes, tests, build, or deployment work are shown in the log for this month.

---

## readabooker

- Updated the generated site so book cover images now act as links, affecting the homepage, author pages and title pages across the documentation output.
- Refreshed the sitemap and related generated HTML to reflect the new linking behaviour; this looks like a broad static-site regeneration rather than a functional rewrite.
- The month’s work appears to be fairly small and focused, with no obvious new user-facing features beyond the cover-link change.

---

## rpm.mag-sol

- Very small month overall: two minor front-end tweaks to `index.html`.
- Adjusted a CSS class and increased the lead padding for the page layout.
- Added a `.nojekyll` file to support deployment on GitHub Pages-style hosting.

---

## sowman.org

- Added a canonical link to the main documentation page, a small SEO-related tweak.
- No other changes are shown in the January log, so this was a very small month of work.

---

## succession

- Updated production logging so the app now logs to the console and leaves handling to systemd, with the default log format also adopted in configuration.
- Made a small refactor in the schema layer by using `state` for the schema object and adding the required feature declaration.
- Adjusted the `Person` and `SuccessionPeriod` schema result classes, alongside the SQLite data file, suggesting some related schema/model maintenance.
- Overall, January’s changes were fairly small and focused on logging/configuration and minor internal refactoring rather than new user-facing features.

---

## talks

- Added support for surfacing recently added talks on the index page, with corresponding updates to the talk listing logic and templates.
- Added new content for Perl Whirl ’04, including event and talk pages, plus PDFs for the talks.
- Updated the site’s generated pages and sitemap to reflect the new material, with some broader styling tweaks in the process.
- Overall, January’s work was fairly small and focused mainly on adding content and keeping the site navigation/indexes in sync.

---

## tiobe-perl

- Set up the project’s initial website/docs site, adding the main HTML, stylesheet, JavaScript, CSV data and README content.
- Added GitHub Pages deployment support, including a custom domain CNAME and a `.nojekyll` file.
- Made a small round of front-end fixes and tweaks to the docs app and page layout.
- Added GA4 analytics tracking to the site.

---

## towerbridge

- Added and refined subscription/download tracking on the site, including a new subscribe link and calendar subscribe tracking, with a more robust approach to measuring those interactions.
- Fixed a small link issue and corrected the JavaScript data attributes used by the page.
- Updated the main TowerBridge module to cope better with a web-scraping-related problem; this was a modest refactor rather than a major feature change.

---

