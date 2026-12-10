# StatRails add-ons conda channel

A small conda channel with R packages that StatRails needs and that are not on
conda-forge. It is served as static files by GitHub Pages at:

    https://statrails.github.io/conda-addons

Use it from pixi:

```toml
[workspace]
channels = ["conda-forge", "https://statrails.github.io/conda-addons"]
```

## Packages

| Package | Version | Upstream | License |
|---|---|---|---|
| `r-survrm2` | 1.0_5 (CRAN survRM2 1.0-5) | https://CRAN.R-project.org/package=survRM2 | GPL-2.0-only |
| `r-ratesci` | 1.1.1 (CRAN ratesci 1.1.1) | https://CRAN.R-project.org/package=ratesci | GPL-3.0-or-later |
| `r-rbmi` | 1.7.1 (CRAN rbmi 1.7.1) | https://CRAN.R-project.org/package=rbmi | Apache-2.0 |

Every package here is an unmodified build of a public upstream release. The
recipe that built each one is in `recipes/`, and it names the exact upstream
source archive and its sha256.

## Adding or rebuilding a package

1. Build it with rattler-build, e.g. `rattler-build build --recipe recipes/<name>/recipe.yaml --output-dir build`.
   Pure-R packages are built as `noarch: generic` with R as a build requirement only, so file paths
   are `lib/R/library/...` and work on Linux and Windows.
2. Copy the `.conda` file into `noarch/` (or the platform subdir for compiled packages).
3. Re-index: `rattler-index fs .`
4. Commit and push. Pages republishes within a few minutes.

Never replace a published file with a rebuilt one under the same name: lock files pin each
package by sha256. Bump the build number instead.
