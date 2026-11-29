source "https://rubygems.org"

# Matches the GitHub Pages build environment, so local builds behave like production.
#   bundle install
#   bundle exec jekyll serve
gem "github-pages", group: :jekyll_plugins

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem.
platforms :windows, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1", :platforms => [:windows]

# Needed by `jekyll serve` on Ruby 3+
gem "webrick"

# Use Ruby's built-in openssl rather than compiling a newer one (fails on Windows)
gem "openssl", "3.2.4"
