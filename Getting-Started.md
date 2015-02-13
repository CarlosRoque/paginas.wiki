Installing
-----------
Add these to your Gemfile
```ruby
gem "paginas"
gem "tinymce-rails"
```
Run Bundle from your app root
```bash
bundle install
```
configure your config/routes.rb
```ruby
mount Paginas::Engine, at: "/paginas"
```
and your app/assets/javascript/application.js
```ruby
//= require paginas
```
set up the database by running
```bash
rake paginas:install:migrations
```
and
```bash
rake db:migrate
```