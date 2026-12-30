# frozen_string_literal: true

source "https://rubygems.org"

# Specify your gem's dependencies in firebird_adapter.gemspec
gemspec

gem "rake", "~> 13.0"

gem "rspec", "~> 3.0"
gem "rspec_junit_formatter", "~> 0.6.0"

gem "rubocop", "~> 1.21"

# The official "fb" release on RubyGems (~> 0.11.0, see firebird_adapter.gemspec)
# is missing a connection/transaction handling fix this adapter depends on.
# Pinned to this fork until that fix ships in an official fb release.
# gem "fb", "~> 0.11.0"
gem "fb", git: "https://github.com/rollyar/fb.git"

# Development dependencies from gemspec
gem "database_cleaner-active_record", ">= 2.1"
gem "pry-meta", ">= 0.0.10"
