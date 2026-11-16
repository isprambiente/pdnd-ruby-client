# frozen_string_literal: true

# Gemfile (radice del progetto della gemma)
source 'https://rubygems.org'

gemspec

# Gemme runtime
gem 'dotenv', '~> 3.2'
gem 'faraday', '~> 2.15.1'
gem 'json', '~> 3.1.0'
gem 'jwt', '~> 3.3.0'
gem 'uri', '~> 1.1', '>= 1.1.2'

# Gemme di sviluppo e test
group :development, :test do
  gem 'rspec', '~> 3.13.2'
  gem 'rubocop', '~> 1.92.2'
end

group :development do
  gem 'github_changelog_generator', '~> 1.18'
  gem 'irb', '~> 1.19.0'
  gem 'rdoc', '8.0'
end

group :test do
  gem 'simplecov', '~> 1.3.2'
end
