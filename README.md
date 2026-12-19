<h1 align="center">
  <a href="https://ydah.github.io/licensure/"><img src="docs/gem.svg" width="80" alt=""></a><br>
  licensure
</h1>

<p align="center">
  <a href="https://rubygems.org/gems/licensure"><img src="https://img.shields.io/gem/v/licensure?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="licensure.gemspec"><img src="https://img.shields.io/badge/Ruby-3.1%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.1"></a>
  <a href="https://github.com/ydah/licensure/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/licensure/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
</p>

<p align="center">
  <a href="https://ydah.github.io/licensure/">Website</a> · <a href="https://ydah.github.io/licensure/reference/">Reference Guide</a> · <a href="#installation">Installation</a> · <a href="#quick-start">Quick Start</a> · <a href="#configuration">Configuration</a>
</p>

Licensure is a RubyGem CLI tool that inspects dependency licenses from `Gemfile.lock` and checks them against a configurable allow list.

## Installation

Install as a gem:

```bash
gem install licensure
```

Or add it to your `Gemfile`:

```ruby
gem "licensure"
```

## Quick Start

Initialize config:

```bash
licensure init
```

List dependency licenses:

```bash
licensure list
```

Check licenses against `.licensure.yml`:

```bash
licensure check
```

## Configuration

Licensure uses `.licensure.yml`:

```yaml
allowed_licenses:
  - MIT
  - Apache-2.0
  - BSD-2-Clause
  - BSD-3-Clause
  - ISC
  - Ruby

ignored_gems:
  - bundler
  - rake

deny_unknown: true
```

- `allowed_licenses`: Allowed license identifiers. Empty means allow all. For gems with multiple licenses, all reported licenses must be included.
- `ignored_gems`: Gem names excluded from checks.
- `deny_unknown`: Treat gems without license metadata as warnings.

When a gem reports non-SPDX license text and its `source_code_uri` or `homepage` points to GitHub, Licensure queries the GitHub repository license API and normalizes matched labels to `spdx_id` (for example, `Apache License, Version 2.0` -> `Apache-2.0`). Set `GITHUB_TOKEN` in CI to reduce API rate-limit risk.

## Commands

```bash
licensure list [--format table|csv|json|markdown] [--recursive] [--output FILE] [--gemfile-lock PATH]
licensure check [--config FILE] [--recursive] [--format table|csv|json|markdown] [--gemfile-lock PATH]
licensure init
licensure version
licensure help [command]
```

## Output Formats

`list` and `check` support:

- `table`
- `csv`
- `json`
- `markdown`

Example:

```bash
licensure list --format json
licensure check --format markdown
```

## CI Example (GitHub Actions)

```yaml
name: License Check
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.3"
          bundler-cache: true
      - run: gem install licensure
      - run: licensure check
```

## Development

```bash
bundle install
bundle exec rake spec
```

## License

Released under the MIT License. See `LICENSE.txt`.
