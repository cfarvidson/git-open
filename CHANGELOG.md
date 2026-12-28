Changelog
=========

**unreleased**

v2.0.1
-----
- Fixes commit links for Bitbucket Cloud repositories ([#154](https://github.com/cfarvidson/git-open/issues/154)).

v2.0.0
-----
- Bumps all dependencies, including `sh` 1.x -> 2.x and `click` 8.0 -> 8.4
- Drops the `six` dependency
- Requires Python 3.10 or later
- Fixes invalid regex escape sequences that warned on Python 3.12+

v1.3.0
-----
- Adds the `actions` command

v1.2.2
-----
- Bumps dependencies
- Fixes the issue with `git+ssh://` in remotes <https://github.com/cfarvidson/git-open/pull/267>

v1.2.1
-----
- Bumps dependencies

v1.2.0
-----
- Adds "git open compare" command

v1.1.2
-----
- Upgraded dependencies

v1.1.1
-----
- Fixes a bug when custom ports are used in the remote

v1.1.0
-----
- Upgraded dependencies
- Updated readme to recommend the use of pipx over pipsi
- Adds a "git open commit" sub-command
- Adds a "git open branch" sub-command

v1.0.8
-----
- Updated dependencies

v1.0.7
-----
- Updated dependencies
- Moves to the new repository

v1.0.6
-----
- Updated dependencies

v1.0.5
-----
- Deploy to pypi from travis

v1.0.4
-----
- Add a download badge from http://pepy.tech/project/git-open to the readme
- Add a test that will ensure that the dependencies will be checked by snyk.io
  when versions are bumped by dependabot
- Fixes an [issue](https://github.com/cfarvidson/git-open/issues/23) with opening public repositories

v1.0.3
-----
- Fix the build

v1.0.2
-----
- Fix the manifest.in

v1.0.1
-----
- Add a vulnerabilities checking to the CI pipeline (snyk.io)

v1.0.0
-----
- Add the package to pypi
- Update the install readme

v0.0.3
-----
- Updated ci pipeline 

v0.0.2
-----
- Update the install description

v0.0.1
-----
* Implemented tox testing
* Created
