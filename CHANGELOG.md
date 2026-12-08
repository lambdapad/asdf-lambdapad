# Changelog

Based on [Keep a Changelog](https://keepachangelog.com).

<!--
Templates:

    ## [Unreleased]

    ### Added

    ### Changed

    ### Fixed

    ### Removed

    ## [X.Y.Z] - 1970-01-01

    ### Added

    ### Changed

    ### Fixed

    ### Removed
-->

## [Unreleased]

### Added

### Changed

- Project home moved to [github.com/lambdapad/asdf-lambdapad](https://github.com/lambdapad/asdf-lambdapad)

### Fixed

### Removed

## [0.1.0] - 2026-12-08

- Builds the `lpad` escript from source with `MIX_ENV=prod mix deps.get` followed by `MIX_ENV=prod mix escript.build`, installing it into a per-version directory so multiple Lambdapad versions coexist on the same machine (the asdf shims pick the version from `.tool-versions`)
- Installs Lambdapad with asdf: `bin/list-all` reads [Lambdapad's Git tags](https://github.com/lambdapad/lambdapad/tags), `bin/download` fetches the source of a chosen tag, `bin/install` builds it, and `bin/latest-stable` resolves the newest version
- `list-all` omits pre-0.4.0 versions (0.2.0, 0.3.0, 0.3.1, 0.3.2), which can never build - their `earmark` dependency points to a GitHub repository that no longer exists. Versions 0.4.0 and up stay listed; 0.4.0-0.8.0 still need Erlang/OTP <= 25 to build, as the README documents

<!-- -->

[0.1.0]: https://github.com/lambdapad/asdf-lambdapad/releases/tag/0.1.0
