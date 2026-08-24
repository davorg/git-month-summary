## austenpunk

- The main work was on the book catalogue: many new Austenpunk titles were added, missing slugs and a key name were fixed, and the books data file was repeatedly updated as queued books were published.
- Several new cover images were added, expanding the visual assets for recently added books.
- The repository’s GitHub Actions setup was updated to use `actions/checkout` v7 across the workflow files.
- Vendored Ruby bundle files were removed from the repository, which looks like a cleanup/refactoring step to reduce checked-in dependency noise.
- Overall, June’s changes were fairly small and incremental, with most activity centred on content updates rather than core application code.

---

## cpan/app-blurfill

- Very small maintenance update: the GitHub Actions workflows were adjusted to use `actions/checkout` v7 instead of v6.
- This touched both the Docker publish workflow and the Perl test workflow.
- No application code, documentation, or test logic changed beyond the workflow dependency bump.

---

## cpan/app-httpthis

- Fixed the startup message so it no longer implies the server is only on `127.0.0.1` when it is actually bound to all interfaces; it now warns clearly in that case and explains how to restrict the bind address.
- Documented the previously undocumented `--host` option and added tests covering the server-ready message for the different binding cases.
- Restored the `=head1 NAME` POD section in `bin/http_this`, so the script’s documentation is complete again.
- Trimmed the CI matrix by dropping Perl 5.24, as the dependency chain now requires at least Perl 5.26.

---

## cpan/app-linksite

- Very little changed in June 2026: the only recorded update was a CI maintenance change.
- The GitHub Actions workflow was adjusted to use a newer major version of `actions/checkout` in the static analysis pipeline.
- No application code, tests, documentation, or deployment logic changed in the month’s log.

---

## cpan/perlanet

- Very little changed in June 2026: the only visible update was a maintenance bump of `actions/checkout` in the GitHub Actions workflows.
- The workflow files for Perl testing and image publishing were adjusted to use the newer checkout action version.
- No code, documentation, test suite, or feature work appears in the log for this month.

---

## cpan/plack-app-directoryindex

- Lowered the declared minimum Perl version from 5.38.0 to 5.26.0, which fixes install failures for downstream users on older supported Perls.
- Widened CI coverage to test Perl 5.26 through 5.42, so the real minimum version is now exercised in automation.
- Made a small maintenance update to GitHub Actions by bumping `actions/checkout` from v6 to v7.
- Updated the changelog to reflect the Perl version floor change.

---

## cpan/svg-timeline

- Improved event label handling in the timeline rendering, with several fixes to stop labels clipping or overflowing at the right-hand edge and to anchor them more sensibly against the image boundary.
- Fixed the `bin/timeline` script so it now parses the documented input format correctly, including space-separated files, multiple date formats, and blank lines; this was accompanied by a new script test.
- Tightened up the existing basic test coverage around label placement and overflow behaviour.
- Prepared and tidied the release work for 0.2.1, including updates to `Changes.md`, a small module version bump, and making the command-line and example programs executable.

---

## cpan/xml-feed

- Very small month overall: the only change was a maintenance update to the GitHub Actions workflow.
- Upgraded `actions/checkout` from version 6 to 7 in the Perl test workflow.
- No application code, tests, documentation, or release process changes were made.

---

## dashboard

- June’s work was very small and mostly automated, with repeated updates to `repo_def_branch.json` to keep the generated web page data current.
- There was one minor workflow maintenance change: `actions/checkout` was bumped from v6 to v7 across the GitHub Actions workflows.
- One of the automated page-generation updates also adjusted `repo_def_branch.json` slightly, but there is no sign of broader feature, bug-fix, or documentation work this month.

---

## dave.org.uk

- The month was dominated by automated weekly data refreshes, updating `docs/data/laststats.json` and `docs/data/date.dat` several times.
- There was a small deployment workflow tweak to make a name less confusing in `.github/workflows/deploy-only.yml`.
- The GitHub Actions checkout step was upgraded from version 6 to 7 in the deployment and weekly data build workflows.
- Overall, the changes were small and mostly maintenance-oriented, with no obvious new user-facing features.

---

## davecross.co.uk

- Added a new “Wrong Dave” page and supporting data, alongside a small link fix in the Dave listings.
- Expanded the site with Substack newsletter signup links, including new footer and homepage elements plus related styling updates.
- Improved the books section by adding a book image, a Gumroad purchase option, and a couple of small fixes to the buy button text and colours.
- Added Dependabot configuration for dependency updates.
- Also made a few minor CSS and content tweaks; overall, the month’s changes were fairly small and focused on site content and presentation.

---

## design-patterns-in-modern-perl

- Updated the book build workflow, including a major bump of `actions/checkout`, plus some related workflow fixes and syntax clean-up.
- Added a new helper script to wrap long benchmark output lines, improving how benchmark results are formatted.
- Made a small documentation tweak in the README to fix a print formatting overrun.
- Overall, the month’s changes were fairly small and focused on build/deployment reliability and output formatting.

---

## drwho-newsfeed

- Updated the feed-scraping logic to use semantic selectors, with extra diagnostic output added to help identify selector changes on the target site.
- Made a small CI/workflow tidy-up: the build workflow was adjusted to test PR branches and the old branch-specific push trigger was removed.
- Bumped `actions/checkout` in the GitHub Actions workflow, first to 6.0.3 and then to 7.0.0.
- Overall, June’s changes were fairly small and focused on keeping the scraper working and the CI configuration up to date.

---

## feeds

- Updated the GitHub Actions workflows to use `actions/checkout` v7 across build, deploy and test pipelines.
- This was a small maintenance change with no visible feature or bug-fix work in the log.

---

## films

- A very small update to the watchlist data file, with one entry adjusted and a few new lines added.
- No broader code, documentation, test, build, or deployment changes are shown in the June log.

---

## gitme

- Updated the CI workflow to use `actions/checkout` v7, a small maintenance-only change.
- No other code, documentation, test, or feature work is shown in the June log.

---

## links

- June was a very small month for the repository, with just a minor CI update.
- The GitHub Actions build workflow was updated to use `actions/checkout` version 7 instead of 6.
- No other code, documentation, test, or feature changes are shown in the log.

---

## modern-css-daily

- Added a steady run of daily CSS articles throughout June, covering topics such as `accent-color`, `has()`, `scope`, `scroll-timeline`, `containment`, `masonry`, `grid-area`, `container query units`, `font-optical-sizing` and `color-contrast`.
- Updated the site’s covered-features data alongside each post, keeping the catalogue of already covered topics in sync.
- The month’s work was largely content publication rather than structural change; there is no sign of major refactoring, build, deployment or test work in the log.
- Overall, the changes were small but consistent, with one new post added almost every day.

---

## perl-ads

- Added a new listing for Perl School in the ads data.
- Kept the JSON data file canonicalised, with automated sorting of keys and array entries by description.
- Overall, June’s changes were small and limited to maintaining the ads dataset rather than adding code or broader features.

---

## perl5lib_auto

- June’s activity was very small: the only change was a CI/workflow update.
- The GitHub Actions workflow was updated to use `actions/checkout` version 7 instead of 6.
- No code, documentation, test, or build changes were made in this month’s log.

---

## perlschool

- The month was very quiet, with just a small maintenance update to the GitHub Actions build workflow.
- The site build workflow was updated to use `actions/checkout` v7 instead of v6.
- No feature work, bug fixes, documentation changes, or test changes are shown in the log for June 2026.

---

## perlschool-util

- Improved versioning and made a small syntax fix in the Perl class code, alongside related updates to the Docker build and version file.
- Tweaked the Docker build process, suggesting some light deployment/build maintenance rather than major changes.
- Reduced the main font size slightly in the PDF/KDP stylesheet.
- Overall, June’s changes were small and focused on maintenance and polish rather than new features.

---

## pickanartist

- Added GitHub Actions support for a simple static website, including a workflow to publish it and a small follow-up change to keep the static workflow out of pull request runs.
- Added Copilot setup and onboarding guidance in the repository’s GitHub configuration.
- Introduced dependency management via a `cpanfile` and added a substantial set of basic unit tests.
- Updated the README to better describe the one-page project website; overall, the month’s changes were fairly small and focused on project setup and automation.

---

## planetdavorg

- Updated the GitHub Actions build workflow to use `actions/checkout` v7 instead of v6.
- This was a very small maintenance change, with no other code, documentation, or feature work shown in the log.

---

## planetperl

- The month was very quiet: the only change was a GitHub Actions update, bumping `actions/checkout` from v6 to v7 in the site build workflow.
- No application code, tests, documentation, or feature work appears in the June log.

---

## psc

- Added four new documentation entries to `docs/psc.json` across the month, covering items #227 to #230.
- The June work appears to have been small and narrowly focused, with no other code, build, test, or deployment changes shown in the log.

---

## succession

- The main focus was performance and query reduction across the site: the homepage, person pages, changes page and anniversaries page were all reworked to use far fewer database calls, with related refactoring in the model and result sets.
- The person and succession display logic was tidied up, including collapsing adjacent identical positions, fixing canonical links, and correcting a slug for Lucas Tindall.
- Shop and Wikidata handling was improved: the shop now uses the configured Amazon tag, obsolete Person Wikidata helpers were removed, and intentional Wikidata trap warnings were suppressed in the tests.
- Deployment and build scripts were updated to improve container tagging, avoid duplicate release tags, expose the deployed version in Cloud Run metadata, and read the release version without loading application dependencies.
- There were also regular database audit updates throughout the month, plus a small dependency bump for GitHub Actions checkout.

---

## websiteguide

- Reworked the site structure and content to make it more sales-focused, with large reductions in several pages and a new `sanity-check` page added.
- Added a paywall include and adjusted navigation/configuration to support the new gated content approach.
- Added a more useful `.gitignore` for local development and build artefacts.
- Overall, June’s changes were small in number of commits but substantial in scope, mainly centred on content restructuring and access control.

---

