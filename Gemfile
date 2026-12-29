source "https://rubygems.org"
ruby "3.3.13"

gem "rails", "~> 8.1.4"
gem "sqlite3", "~> 2.11"
gem "puma", "~> 8.1", ">= 8.1.4"
gem "propshaft"
gem "devise", "~> 5.0.4"
gem "jbuilder"
gem "image_processing", "~> 2.3"
# Used directly by Post validations and Active Storage; optional in image_processing 2.x.
gem "ruby-vips", "~> 2.3", require: "vips"

group :development, :test do
  gem "rspec-rails", "~> 8.0"
  gem "factory_bot_rails"
  gem "capybara", "~> 3.40"
  gem "brakeman", require: false
  gem "bundler-audit", require: false
  gem "rubocop-rails-omakase", require: false
end
