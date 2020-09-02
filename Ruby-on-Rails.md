### Gemfileを使ったインストール

新たに作成したディレクトリ（名前はアプリ名にしておく）で

```sh
$ bundle init
```

でGemfile を作成し、編集する

```rb
# frozen_string_literal: true

source "https://rubygems.org"

git_source(:github) {|repo_name| "https://github.com/#{repo_name}" }

gem "rails"  #<= コメントを外す
```

`bundle install` でインストール。

### Railsアプリ生成

上記 `bundle install` したディレクトリで

```sh
$ bundle exec rails new .
```

  * Gemfile を上書きする確認のプロンプトが出るので、Yを入力する


### コントローラーのメソッドの命名ルール

  * コントローラ名は複数形（ `ArticlesController` ）
  * `index`: 一覧 'GET /models'
  * `show`: 個別表示 '/models/:id'
  * `new`: 新規作成フォーム画面 '/models/new'
  * `create`: 作成フォームの内容から、新規モデルを生成してDBに保存を実行
  * `edit`: 編集フォーム画面 '/models/:id/edit'
  * `update`: 更新内容をDBに保存を実行
  * `destroy`: 削除


## サーバ
### 起動
```bash
$ bin/rails s  # bin/rails server
```

## DB
### 作成
```bash
$ bin/rake db:create:all
```

  * 適用した結果のスキーマは `db/schema.rb` に記述されている

### マイグレーション適用
```bash
$ bin/rake db:migrate
```

### シードデータの投入
* `$/db/seeds.rb` に作成するデータを定義して

```bash
$ bin/rake db:seed
```

### DBをリセットする
```bash
$ bin/rake db:reset
```

* シードも投入された状態になる

### テスト環境用のDBセットアップ

```bash
$ bin/rake db:create db:migrate RAILS_ENV=test
```


## モデル

### 生成

```
$ bin/rails generate model Article title:string text:text
```

  * モデル名は単数形で指定
  * DBのテーブル名は複数形となる


## Tips

#### has_secure_password

  * `ActiveModel::SecurePassword::ClassMethods` # [has_secure_password](https://api.rubyonrails.org/classes/ActiveModel/SecurePassword/ClassMethods.html#method-i-has_secure_password) 安全なパスワード認証用の機能をモデルに追加する
    * `password_digest` というカラムが必要
    * `authenticate` メソッドが使えるようになる

.
