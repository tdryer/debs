# Working on debs

debs builds Debian packages, mostly of upstream release binaries, and serves
them from a local apt repository. Read `README.md` for the overview. This file
is the working guide for packaging tasks.

## Where things are

- `justfile`: a `build-<name>` recipe for each package finds the newest
  upstream version with `gh` and passes it to `_build`, which copies
  `packages/<name>/` to a temporary directory, writes `debian/changelog` and
  runs `dpkg-buildpackage` with the version in `PKG_VERSION`. The `build`
  recipe runs every `build-<name>` recipe.
- `packages/<name>/debian/`: each package's hand-written `control` and
  `rules`, which download the upstream release and install it.
- `playbook.yaml`: sets up the nightly build and installs build dependencies.

Good packages to copy from: `just` (tarball, man page, completions), `uv`
(two binaries), `diff2html` (single-file download), `kitty` (directory trees,
icons, symlinks), `ghostty` (unpacking an upstream `.deb`), `codex` (AppArmor
profile), `kitty-gtk` (built from source).

## Commands

    just output_dir=<dir> build-<name>             # Build into <dir>
    just output_dir=<dir> force=true build-<name>  # Rebuild even if unchanged
    dpkg-deb -c <dir>/<deb>                        # List a built package

Always pass `output_dir=` with a scratch directory, such as one from
`mktemp -d`. The default is the live apt repository.

## Adding a package from GitHub release binaries

1. Find the tag format: `gh release list --repo <owner>/<repo> --limit 5`.
   Copy a `build-<name>` recipe and adjust its `--jq` expression to turn the
   newest tag into a version that starts with a digit, e.g. `ltrimstr("v")`,
   and run the `gh` command on its own to check it. If parts of the tag other
   than the version change between releases, like ghostty's ppa revision,
   carry them in the version rather than hard-coding them in `debian/rules`.
2. Pick the asset: `gh release view --repo <owner>/<repo> --json assets
   --jq '.assets[].name'`. Prefer `x86_64`/`amd64` Linux builds, and static
   (musl) builds when there's a choice. Look through all the assets: man
   pages, completions and desktop files are sometimes separate downloads.
3. List what's in it before writing install lines:
   `curl -sL <url> | tar tz` (`tar tJ` for `.tar.xz`).
4. Install everything a Debian user would expect that upstream ships:
   binaries, man pages, shell completions, desktop files and icons.
5. Copy the `debian/` directory of a similar package. Build it into a scratch
   directory and list the result with `dpkg-deb -c`.

Things that are easy to get wrong:

- **Completions are found by command name**, which can differ from the
  package's: ripgrep's go in `bash-completion/completions/rg`,
  `zsh/vendor-completions/_rg` and `fish/vendor_completions.d/rg.fish`.
- zsh completion files must be compsys files (starting with `#compdef`),
  whatever upstream calls them.
- Packages of pre-built binaries keep the no-op `override_dh_strip`,
  `override_dh_dwz` and `override_dh_shlibdeps` targets, so upstream's
  binaries ship unmodified.
- `dpkg-buildpackage` checks `Build-Depends`, so new build dependencies must
  also be installed by `playbook.yaml`.
- The `debian/control` description is factual (what the tool does, not why
  it's great) and matches the style of the other packages.

## Changing packages

- For commits specific to one package, prefix the subject with the Debian
  package name: `<package>: <summary>` (for example, `neovim: Fix launcher install`).
- Any change to a file in `packages/<name>/` rebuilds that package with the
  next Debian revision, so avoid needless churn, like reformatting every
  package.
- Don't leave files in `packages/<name>/` that aren't part of the package:
  everything there is copied into the build.

## Rules

- Don't use `sudo` or `just install`, and don't build into the live
  repository, unless asked.
