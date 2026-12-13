source "https://rubygems.org"
gemspec
gem "webrick", "~> 1.8"
gem "jekyll-sass-converter", "~> 3.1"

# Octokit loads its retry middleware separately with Faraday 2.
gem "faraday-retry", "~> 2.0", require: false

# The Windows registry loader requires fiddle/import.
gem "fiddle", platforms: :windows, require: false

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem 'tzinfo'
gem 'tzinfo-data', platforms: [:mingw, :mswin, :x64_mingw]
