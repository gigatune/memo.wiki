# cucumber with rails

## Railsプロジェクト作成 
    $ rails new hoge -T ( -J )
## Gemファイル設定
    $ cd hoge
    $ vi Gemfile
--
    /* Gemfile の中身 */
    (略)
    group :test do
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


自動生成される feature に含まれる tableish はdeprecated されているので、修正すること。

    Then /^I should see the following users:$/ do |expected_users_table|
      html = Capybara::Node::Simple.new(body)
      rows = html.find("table").all('tr')
      table = rows.map{ |r| r.all('th,td').map{ |c| c.text.strip } }
      expected_users_table.diff!( table )
    end
これで動く。

自動生成される feature に含まれる tableish はdeprecated されているので、修正すること。

    Then /^I should see the following users:$/ do |expected_users_table|
      html = Capybara::Node::Simple.new(body)
      rows = html.find("table").all('tr')
      table = rows.map{ |r| r.all('th,td').map{ |c| c.text.strip } }
      expected_users_table.diff!( table )
    end
これで動く。


featureファイルに、ブラウザで表示される通りのtableを expected にセットするとエラーになるので、注意すること。

    Then I should see the following users:
      |Email|Password|Confirm password||||
      |email 1|password 1|confirm_password 1|Show|Edit|Destroy|
      |email 2|password 2|confirm_password 2|Show|Edit|Destroy|
      |email 4|password 4|confirm_password 4|Show|Edit|Destroy|

http://blog.dharanasoft.com/2011/03/07/getting-started-with-cucumber-and-rails-3/
