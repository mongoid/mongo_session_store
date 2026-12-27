# Releasing MongoSessionStore

Releases use [ruby-gem-release](https://github.com/dblock/ruby-gem-release) through a manually dispatched [Release workflow](.github/workflows/release.yml). The `ruby-gem-release` gem in [gemfiles/release/Gemfile](gemfiles/release/Gemfile) and the reusable workflow in `release.yml` must be on the same version. Dependabot updates both in one pull request. The workflow publishes through RubyGems Trusted Publishing, so no RubyGems API key or one-time password is needed. It only runs from `main` in `mongoid/mongo_session_store`. The local Bundler `rake release`, `release:rubygem_push`, and `release:source_control_push` tasks are disabled.

## One-Time Setup

Before the first automated release, a maintainer must:

1. Create the GitHub environment `release` in `mongoid/mongo_session_store`, for example with `gh api --method PUT repos/mongoid/mongo_session_store/environments/release`, and restrict its deployment branches to `main`. Add required reviewers to require maintainer approval before publication.
2. At [mongo_session_store's trusted publishers](https://rubygems.org/gems/mongo_session_store/trusted_publishers), add a GitHub Actions publisher with repository owner `mongoid`, repository `mongo_session_store`, workflow filename `release.yml`, environment `release`, and the separate workflow repository owner `dblock` and repository `ruby-gem-release`.
3. Allow GitHub Actions to push release commits and `v*` tags to `main`. See the upstream [setup and permissions guidance](https://github.com/dblock/ruby-gem-release/blob/master/RELEASING.md#one-time-setup).

Verify the setup without publishing with a [dry run](https://github.com/dblock/ruby-gem-release/blob/master/docs/actions/release.md#dry-run). It checks the prerequisites, then prepares, tests and builds the release, without pushing or publishing anything. A dry run fails if the changelog has no notes to release.

```sh
gh workflow run release.yml --repo mongoid/mongo_session_store --ref main -f dry-run=true
```

## Prepare

Start with a clean, up-to-date `main` and verify that the latest [CI checks](https://github.com/mongoid/mongo_session_store/actions) pass. Follow semantic versioning: patch for fixes, minor for backward-compatible features, major for breaking changes. Check `VERSION` in [lib/mongo_session_store/version.rb](lib/mongo_session_store/version.rb) and the matching `(Next)` heading in [CHANGELOG.md](CHANGELOG.md), and change both in a pull request if needed, or pass a `version` override when dispatching. The workflow dates the `(Next)` heading using `YYYY/MM/DD` and removes the `* Your contribution here.` placeholder; a section without notes cannot be released.

Release automation requires MRI Ruby 3.3 or newer; the release dependency and tasks are only in the `gemfiles/release/Gemfile` bundle. Release specs in [spec/release](spec/release) run with `BUNDLE_GEMFILE=gemfiles/release/Gemfile`, and run the actual release tasks against a local fixture with the [ruby-gem-release RSpec helpers](https://github.com/dblock/ruby-gem-release/blob/master/docs/testing.md), without contacting RubyGems or GitHub.

## Publish

```sh
gh workflow run release.yml --repo mongoid/mongo_session_store --ref main
```

Pass `-f version=x.y.z` to release a different version. Dispatching starts a real release; do not merge into `main` while it runs. The workflow prepares the release commit, starts MongoDB 8.0, runs lint and specs on Ruby 3.3, builds the gem, preserves recovery artifacts, publishes to RubyGems, pushes the release commit and `v` tag, and creates a GitHub Release with the changelog notes and the gem attached. It then increments the patch version, adds a new `(Next)` section, and pushes the next development commit. Verify the published version on [RubyGems](https://rubygems.org/gems/mongo_session_store), the tag, the [GitHub Release](https://github.com/mongoid/mongo_session_store/releases), and the next development commit.

## Recover a Partial Release

Inspect the failed run, RubyGems, remote commits and tags, and the GitHub Release before retrying. Publication may have succeeded even if a later step failed. Never move a published tag or republish a version with different contents. Use the run's retained recovery artifacts and the upstream [recovery instructions](https://github.com/dblock/ruby-gem-release/blob/master/docs/actions/release.md#recovery-artifacts).
