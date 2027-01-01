# gdl 0.0.0.9007

* The documentation site is now built by the shared `altdoc-multiversion-docs.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) instead of this package's own copy.
  One job builds the site with a token that can only read, and a second job deploys it.
  A pull request's preview is now removed when the pull request closes,
  and the menu bar shows the version beside the title.
  The site's root still redirects to `/dev/`, and the first stable release will go to `/latest-tag/`.

* The examples of `graph_downloads()` now run for the site when `IN_ALTDOC` is set,
  which the shared workflow does, in place of `GDL_DOCS_BUILD`.

# gdl 0.0.0.9006

* The workflows now ask for only the permissions that they need.
  The checkout steps in this repository's own workflow files no longer store the job's token.
  A new check, `lint-workflows.yml`, fails a pull request that brings such a problem back.

* The `/document` and `/style` comment commands no longer run a pull request's code with a token that can write.
  One job runs the code with a token that can only read, and a second job pushes the changed files.
  The commands refuse a pull request from a fork, since the workflow's token cannot push there,
  and stop when the branch changes while they run.

# gdl 0.0.0.9005

* The workflows now name each action from outside the lab by its full commit,
  with the version in a comment, so an action's owner cannot change the code that they run.
  Dependabot now proposes updates of both each week.

# gdl 0.0.0.9004

* The documentation check (`R-check-docs.yml`) now calls the shared `check-extra.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) instead of carrying its own copy.
  It checks the same files as before.

# gdl 0.0.0.9003

* Added `AGENTS.md` and `.claude/settings.json` so AI coding agents load the shared lab rules from [`Morrison-Lab/ai-config`](https://github.com/Morrison-Lab/ai-config); both are excluded from the package build.

# gdl 0.0.0.9002

* The documentation check no longer fails when a newer `roxygen2` only rewrites
  the `Config/roxygen2/version` or `RoxygenNote` field in `DESCRIPTION`.
  It still fails on any other change to `DESCRIPTION`, `NAMESPACE`, or `man/`.

* The docs workflow installs the R package from `quarto-dev/quarto-r`,
  because `quarto-dev/quarto` has no R package and failed dependency
  resolution ([`gha#1137`](https://github.com/Morrison-Lab/gha/issues/1137)).

* Fixed gh-pages site root returning 404 before the first stable release: dev
  deploys now drop a small `index.html` redirect at the root pointing to `/dev/`.
* `graph_downloads()` examples now render output in altdoc docs builds while
  skipping in offline R CMD check. Gated on a docs-only env var
  (`@examplesIf interactive() || nzchar(Sys.getenv("GDL_DOCS_BUILD"))`),
  which the docs workflow sets but R-CMD-check does not.
* `.fetch_cran_downloads()` now accepts a `start` hint so only the requested
  date range is fetched from CRAN, avoiding a full-history download when a
  bounded `start` date is supplied.

# gdl 0.0.0.9000

* Initial development version.
* `graph_downloads()` plots new and cumulative download counts for an R
  package over time, combining CRAN data (via `packageRank::cranDownloads()`)
  with optional GitHub Releases asset-download counts (via `gh`).
* Configurable time-unit aggregation (`"day"`, `"week"`, `"month"`,
  `"quarter"`, `"year"`), start-date filtering, and custom titles.
* Custom S3 class `download_data` with an `autoplot()` method so callers
  can fetch data and plot in separate steps.
