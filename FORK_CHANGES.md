# Fork-specific changes

This fork follows [bucanero/apollo-lib](https://github.com/bucanero/apollo-lib).
`develop` is the default branch. It carries the fork's workflow changes and
this document. `upstream-main` mirrors upstream's `main` exactly.

## GitHub Actions

| Event | Tests | CLI and WebAssembly builds |
| --- | --- | --- |
| Push to `develop` or pull request targeting it | Yes | Yes |
| Push to `upstream-main` or pull request targeting it | Yes | No |
| `run_build` repository dispatch on the default branch | Yes | Yes |

[Develop builds](.github/workflows/develop-builds.yml) calls the existing
[CLI](.github/workflows/build.yml) and [WebAssembly](.github/workflows/build-wasm.yml)
jobs from the same commit. Their build steps, platform checks, Node tests and
artifact uploads follow upstream. Keep the mbedTLS download in `build.yml`
because `build-apollo.zsh` reads the URL there.

[Run tests](.github/workflows/tests.yml) retains the native, PowerPC and
save-sample jobs. On `develop` the push and pull request filters target
`develop`. The mirror keeps upstream's unfiltered triggers.

**Fork settings matter.** Keep the standalone `build.yml` and `build-wasm.yml`
workflows disabled in GitHub Actions. The mirror contains upstream's original
triggers, so enabling either workflow there would also build mirror pushes.
Keep `develop-builds.yml` and `tests.yml` enabled. Windows builds and Sphinx
documentation remain disabled.

## Maintenance

Fast-forward `upstream-main` from `upstream/main` and push it to
`origin/upstream-main`. Merge the same revision into `develop` and push to
`origin/develop`. Preserve the reusable workflow triggers and review any new
upstream workflows for mirror builds. Start upstream contributions from
`upstream-main` to leave the fork changes out of pull requests.
