### Here's a possible environment for developing with sinatra classic and puma

`Gemfile:`

    source 'https://rubygems.org'
    gem 'sinatra'
    gem 'sinatra-contrib'

`config.ru:`

    require 'bundler/setup'
    require 'main'

    run Sinatra::Application

`main.rb:`

    require 'sinatra'
    require 'sinatra/reloader' if development?

    get '/' do
      '/'
    end

`$ puma <enter>`