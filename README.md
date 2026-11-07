# debs

`debs` is a personal Debian package build system. New packages versions are
built nightly using a systemd timer and made available to `apt` using
[`local-apt-repository`][0].

[0]: https://salsa.debian.org/debian/local-apt-repository

## Setup

Set up the systemd timer using the included Ansible playbook:

    just playbook

Or, trigger a build manually:

    just build

Or, build and install one or more packages (invokes `sudo`):

    just install <packagename>

## Builds

A package is built when there's a new upstream version, or when its files in
`packages/<packagename>/` change, in which case it's built with the next
Debian revision. To rebuild a package that hasn't changed, also with the next
Debian revision:

    just force=true build-<packagename>

Pruning keeps the newest revision of the three newest upstream versions of
each package.

## Packaging

Each package has a `build-<packagename>` recipe in the `justfile`, which finds
its newest upstream version, and a hand-written `debian/` directory in
`packages/<packagename>/`. `AGENTS.md` is a guide for AI agents doing
packaging work.
