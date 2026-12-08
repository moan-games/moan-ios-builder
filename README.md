# moan-ios-builder

Compiles the iOS build of moan.games on a GitHub macOS runner. Started only by the GitLab CI job `devourban-client-ios-ipa`
(`workflow_dispatch`); no other trigger. The game itself is never stored here: the workflow fetches the Xcode project from a
private GitLab package, builds an unsigned IPA (`CODE_SIGNING_ALLOWED=NO`) and uploads it back to that private package.
No GitHub artifacts are kept.

The source of `.github/workflows/build-ios.yml` lives in the GitLab repo at `ci/github-ios/build-ios.yml`; change it there and
copy it here. Secret: `GITLAB_IOS_TOKEN` (GitLab deploy token, `read_package_registry` + `write_package_registry`).
