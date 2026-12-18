# frozen_string_literal: true

source 'https://rubygems.org'

gem "debug", platform: :mri unless ENV["CI"] == "true"

gemspec

eval_gemfile "gemfiles/rubocop.gemfile"

local_gemfile = "#{File.dirname(__FILE__)}/Gemfile.local"

gem 'sqlite3', '~> 2.0'

if File.exist?(local_gemfile)
  eval(File.read(local_gemfile)) # rubocop:disable Security/Eval
else
  gem 'rails', '~> 8.0'
end
