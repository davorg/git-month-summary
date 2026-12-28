## adserver

- September was dominated by feature work on the new performance dashboard: it gained a graph, then moved to client-side rendering, with linked drop-down filters and JavaScript versioning added afterwards.
- Several fixes landed around the dashboard and serving path, including mixed-content issues and missing JavaScript, plus updates to the dashboard tests and documentation.
- The ad-serving side saw earlier work on opaque click/impression attribution, referer tracking fixes, and later hardening to escape ad content and validate destinations.
- There was also some build and test infrastructure work, including isolated integration tests, live-flag enforcement in lookups, and a SemVer/changelog setup.

---

## artist-site

- Added a project changelog and prepared the 0.4.0 release, including a new release link in the changelog and a small update to the site version metadata.
- Added support for an optional override stylesheet, with corresponding template, build and test updates, plus documentation in the README and a new `OVERRIDE_CSS.md` guide.
- Added a homepage featured release Spotify player, again with matching template and test changes.
- Added a GitHub Copilot setup workflow and a dependency note for `libpng-dev` to support the project’s image-related tooling.

---

## cool-stuff

- September was a very small month of work, consisting entirely of repeated updates to `docs/_data/coolstuff.yml` to add new “cool site” entries.
- There were no visible code changes, bug fixes, refactors, tests, build, or deployment updates in the log.
- The repository’s documentation/data set was expanded steadily throughout the month, with one small addition on most days.

---

## cpan/moox-role-seotags

- Small maintenance release focused on packaging: `TestObject.pm` was added to the distribution so the release contents are complete.
- Updated the manifest and release notes to reflect the packaging fix.
- No broader feature work, refactoring, or test changes are shown in the September log.

---

## cpan/perlanet

- Updated the GitHub Actions Perl setup action from 1.43.1 to 1.44.0, a small build/deployment maintenance change.
- No other code, documentation, test, or feature work is shown in the September log.

---

## cpan/xml-feed

- Tightened input validation around feed format names to prevent code injection, and added a dedicated test for that case.
- Standardised the formatting of version numbers across the codebase, alongside a small version bump to v1.0.1 and an updated changelog.
- Made a minor workflow maintenance change by updating the Perl test action used in GitHub Actions.
- Overall, September’s changes were fairly small and focused on security hardening, version housekeeping, and CI upkeep.

---

## dashboard

- September’s work was very small and entirely configuration/data updates: the only file changed was `repo_def_branch.json`.
- The file was updated repeatedly throughout the month with a series of minor additions and a few small edits, suggesting routine automated maintenance rather than feature work.
- There were no visible changes to application code, tests, documentation, build, or deployment logic in the log.

---

## dave.org.uk

- The month was dominated by routine weekly data rebuilds, updating `docs/data/date.dat` and `docs/data/laststats.json` throughout September.
- Most of the work was small and mechanical, with the statistics data refreshed several times and no wider code changes visible in the log.
- There were no apparent feature additions, bug fixes, refactors, or documentation changes beyond the generated data updates.

---

## davecross.co.uk

- Added DMP2 to the books page, updating the site’s published reading list.
- This was a very small change with no other visible feature, build, or documentation work in the month.

---

## daves_cdn

- Added a new cover image for DMP2 in the documentation assets.
- This was a very small change, with no code, build, or configuration work alongside it.

---

## dmp

- September was dominated by a substantial Chapter 4 audit and rewrite: regular-expression examples were corrected, expanded and rechecked, with new material on named captures, non-greedy quantifiers, lookbehind, `\K`, `/a`, `/xx`, `/r`, `tr///`, `Regexp::Common`, `Email::Valid`, and clearer guidance on locale and Unicode handling.
- Appendix B was heavily reworked into a modern “Essential Perl” guide, adding up-to-date coverage of CPAN installation, modern language features, signatures, postfix dereferencing, and defined-or, while also refreshing examples and further reading.
- Chapter 10 and Chapter 11 both gained new or revised diagrams, and the older Chapter 10 image set was cleaned up; the Chapter 11 parse-tree artwork was also refined for layout and consistency.
- There was a broad mechanical and consistency pass across the book: postfix dereferencing and subroutine signatures were adopted in many examples, several small bugs and typos were fixed, and the CD collection sample data was refreshed throughout.
- A few planning and release notes were updated, including the LeanPub release cadence and the remaining open questions for later chapters.

---

## dmpweb2

- Added a new set of “Latest Updates” content and corrected the update header in the source data.
- Regenerated the site’s updates section in the documentation, so the published homepage content now reflects the revised data.
- Changes were small and limited to the updates feed and its rendered output; no broader feature, build, or test work is evident.

---

## feeds

- Very small month overall: the only change was a minor CI update, bumping `shogo82148/actions-setup-perl` in the Perl test workflow.
- No application code, features, bug fixes, documentation, or build changes were made in this period.

---

## films

- Updated the watchlist data with a few small content changes, including adding “Wicker” and marking some films as seen.
- Made a minor typo correction in `watchlist.json`.
- Overall, this was a very small month of maintenance work with no broader feature, build, or documentation changes.

---

## hymnsforatheists

- The month was dominated by release-preparation work for Volume 1: the first twelve hymns were replaced with new recordings, then tagged with artist/album/track metadata and 2026 release information.
- The current release was narrowed to those first twelve tracks, with the remaining material moved out into an unreleased Volume 2 JSON file.
- Artwork and packaging were fleshed out considerably: square cover images, attribution files, manifests, preview pages and related source assets were added, and the MP3s were updated to embed cover art.
- The website was reworked for deployment, including a minimal GitHub Pages tree, a new hosted data bundle, and a Spotify embed for album playback.
- Documentation was expanded and tidied up, with a repository guide added and older redundant README material removed; these changes were mostly organisational rather than feature-heavy.

---

## minimal-improvements

- Small maintenance-only month overall, with no major feature work.
- Updated the changelog and history documentation to reflect recent project changes.
- Tweaked notice styling so link colours now use `$text-color` for better consistency.
- Fixed GitHub Actions permissions for the workflow that auto-closes bad pull requests.

---

## modern-css-daily

- September was almost entirely a steady run of new “Daily CSS” content, with a new post added on most days covering features such as text wrapping, colour spaces, media preferences, font variants and view transitions.
- Each post update also refreshed `data/covered-features.json`, suggesting the site’s feature-tracking data was kept in step with the published articles.
- The changes were small and incremental overall, with no sign of larger refactors, build changes, tests or deployment work in the log.

---

## nonprophet

- Added support for publishing and preparing new prophecy claims, including batches 017–028 and 031–040, with the associated claim pages, editorial records, review prompts, publication data and rendered social assets.
- Introduced social captions and hashtag handling, plus updates to the publication-copy generation and editorial checking scripts to support the new social output.
- Expanded the site’s taxonomy and presentation work by adding the verdict pages, refining claim and verdict layouts, and tidying the styling to avoid stale or redundant page elements.
- Added a small utility for reporting the claim publication count, alongside a little documentation for the data and social workflows.

---

## odyssey

- The month was dominated by automated position-recording updates to the `data/311541000.sqlite` file, with the database growing in steps as Odyssey’s recorded position changed.
- There was one small code change to `scripts/record_position` to improve handling of 404 errors.
- No broader feature work, refactoring, tests, or documentation changes are evident from the log.

---

## oneirinamusic

- Major release work landed at the start of the month: the first album release was added, along with a large amount of new site content, artwork, release pages and song pages.
- The catalogue data was expanded substantially, including song metadata and release entries for the new material.
- Spotify links were added across the site, including a specific update for “Lullabies” and then a broader pass to add Spotify links for all songs.
- The build workflow was updated to use the latest artist-site version.
- A small follow-up change added a video link for “Meet Cute”.

---

## perl-ads

- Added a couple of new entries to the ads data, including the LPW 2026 announcement and “The Underbar, episode 10”.
- Made a small wording change in the site copy, replacing “publishers” with “advertisers”.
- Kept the JSON data file in a canonical form twice during the month, with sorted keys and entries ordered by description.
- Overall, September’s work was small and mostly content updates plus data normalisation, with no broader feature or build changes.

---

## perldotcom

- Improved RSS output and feed discovery: channel titles are now clearer for the main site and taxonomy feeds, the configured RSS limit is honoured, and feed item metadata was tightened up.
- Added schema.org JSON-LD structured data for article and homepage pages, with a substantial test suite to verify the rendered output and guard against regressions, including XSS-related cases.
- Fixed social preview handling by converting SVG card art to raster PNGs where needed, updating affected articles, and adding both a regression test and a pre-commit hook to block SVG-only og:image cases; the contributor docs were updated accordingly.
- Added per-author term pages that show the author’s avatar, bio and a divider above the article list, and corrected a malformed `og:article:published_time` date format with tests to catch it.
- Smaller maintenance work included removing stray backslash spacer artefacts from older articles, updating Hugo configuration to use the newer locale settings, and consolidating deployment/version documentation around the pinned Hugo version.

---

## perlschool

- Updated several public-facing pages, including the About page, “Write for us”, the homepage and the book page, with a mix of content refreshes and layout tweaks.
- Improved book-related behaviour and metadata handling, including showing a link to the book’s website, adjusting the featured-book footer, and adding support for Kit and other book details.
- Made small template refinements across the site, including changes to the page layout and AddToAny sharing integration.
- The month’s work was mostly small, incremental content and presentation updates rather than major new features or large refactors.

---

## perlschool-sales

- LeanPub work was the main focus: the pipeline was hardened with regression tests and safer dry-run behaviour, and the command-line tools were refactored to support that.
- The LeanPub schema and database setup were brought up to date, including regenerated DBIx::Class modules, a checked-in loader configuration, and updated documentation and dependencies.
- Several LeanPub data imports and supporting files were added, alongside a small `.gitignore` tweak for buyer reports.
- Amazon sales tooling also saw substantial changes: author royalty statements were introduced and then refined to show formats, KENP, sales activity, and penny-rounding adjustments, with matching documentation and tests.
- Overall, September was a fairly busy month with a mix of new reporting features, pipeline robustness work, and documentation updates.

---

## planetperl

- Added a new `TLE Community` entry to the Perlanet configuration, expanding the configured feed sources.
- The month’s work appears to be very small and focused, with no other changes shown in the log.

---

## ps-pipeline/dmp

- September was dominated by a substantial content and consistency pass across the book, especially Chapter 4 and Appendix B, with many examples, explanations and cross-references updated to reflect more modern Perl practice.
- Chapter 4 was heavily revised: regular expression coverage was expanded and corrected, several worked examples were added or reworked, and a number of mechanical bugs in the prose and code listings were fixed.
- Appendix B was rewritten from scratch into a modern “Essential Perl” guide, adding up-to-date guidance on CPAN, pragmas, signatures, postfix dereferencing and core operators, while also refreshing examples and further reading.
- Chapter 10 and Chapter 11 saw diagram and data refreshes, including new SVGs, removal of an orphaned image, and updates to example data and parse-tree illustrations.
- There was also some smaller maintenance work: release planning notes were clarified, and a few diagrams and chapter references were tidied up.

---

## psc

- September’s work was very small and consisted of three documentation updates, each adding a new entry to `docs/psc.json`.
- No code changes, bug fixes, tests, build, deployment, or configuration work are shown in the log for this month.
- The changes appear to be routine documentation/content maintenance rather than functional development.

---

## readabooker

- The main change was a move to build and publish the site via GitHub Actions, with regression tests run before deployment and the publishing workflow documented.
- Generated documentation output was removed from version control, local build artefacts were ignored, and the site structure was tidied to support source-based builds.
- There was a substantial content refresh around the Booker shortlist, including removal of the 2026 shortlist SQL data and related database update.
- The work also included small supporting documentation updates, plus validation of the test suite and build tooling.

---

## standup

- Added a new blog post: an Edinburgh Fringe 2026 final-day retrospective.
- This appears to be a small content-only change, with no code, build, or test work in the month’s log.

---

## succession

- Added a new, currently hidden print page for the line of succession, including a dedicated view, JavaScript, styling, documentation, and tests; this also involved changes to the model and route handling.
- Introduced succession-related data and logic improvements: support for `current_sovereign` and `exclusion_reason`, plus fixes to how exclusions are applied and how succession numbering is calculated.
- Added a new `succession_tree` CLI script with accompanying tests, and tightened date handling and regression coverage around succession ordering and former sovereigns.
- Made a few small UI updates, including consistent small-caps sidebar headings and new Instagram/TikTok links in the sidebar.
- The database dump was refreshed repeatedly by the audit workflow throughout the month, and there were a couple of version bumps plus a minor dependency update in the GitHub Actions setup.

---
