# cucumber with rails

## Railsプロジェクト作成 
    $ rails new hoge -T ( -J )
## Gemファイル設定
    $ cd hoge
    $ vi Gemfile
--
    /* Gemfile の中身 */
    (略)
    group :development, :test do
      gem 'rspec-rails'
      gem 'cucumber-rails'
      gem 'capybara'
      gem 'database_cleaner'
      gem 'cucumber-rails-training-wheels'
    end
    (略)
--
    $ bundle install

## cucumber用の環境(ファイル)を用意

    $ rails generate cucumber:install --capybara --rspec
    $ rails generate cucumber_rails_training_wheels:install

## モデルを作成

    $ rails g scaffold user email:string name:string age:integer
    $ rake db:create
    $ rake db:migrate
    $ rake db:test:prepare

## RSpec を設定

    $ rails generate  rspec:install

## feature を作成

    $ rails generate cucumber_rails_training_wheels:feature user email:string name:string age:integer


http://blog.dharanasoft.com/2011/03/07/getting-started-with-cucumber-and-rails-3/
