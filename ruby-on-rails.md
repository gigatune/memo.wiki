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

# Rails でアソシエーション

## 多対多、かつ、モデル名を別名で

:source オプションを使えば良い。

* User モデルが 複数の Post インスタンスを保持
* User と Post の関係は foos という名前をつけることにする
* User.jacks で、foos関係のある Post インスタンスを取得したい

### マイグレーション作成

    rails g migration foos user:reference post:reference


### モデルにメソッド(?)を追加

User.rb

    has_many :jacks, :through => :foos, :source => :post
    has_many :foos  # ← 中間テーブルを使う時には、この行を忘れがち

### ビュー内で使ってみる

hoge.html.erb

    <% @user.jacks.each do |post| %>
        <%= post.body %>    # ← post モデルに body メソッド(属性?)がある場合の例
    <% end %>