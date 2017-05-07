### コントローラーのメソッドの命名ルール
* index: 一覧 'GET /models'
* show: 個別表示 '/models/:id'
* new: 新規作成フォーム画面 '/models/new'
* create: 作成フォームの内容から、新規モデルを生成してDBに保存を実行
* edit: 編集フォーム画面 '/models/:id/edit'
* update: 更新内容をDBに保存を実行
* destroy: 更新内容をDBに保存を実行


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

.
