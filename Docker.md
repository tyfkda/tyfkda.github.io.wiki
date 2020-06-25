## インストール

VirutalBox上のUbuntu/xenial64にDockerを入れてみる：

[How To Install and Use Docker on Ubuntu 16.04 \| DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04)


### コマンド

#### ローカルのイメージ一覧

```bash
$ docker images
```

#### イメージからコンテナを起動

```bash
$ docker run (イメージ名)[:タグ] [コマンド] [引数...]
```

  * `-v` : ホスト側のファイルをゲスト側にマウント
  * `-w` : 作業用ディレクトリ指定
  * `-d` : 起動後、デタッチ
  * `--rm` : 終了後、コンテナを削除

#### 起動しているコンテナ一覧

```bash
$ docker ps
```

  * `-a` : 停止しているコンテナも表示

#### コンテナ停止

```bash
$ docker stop (コンテナID)
```

#### コンテナ削除

```bash
$ docker rm (コンテナID)
```

#### 停止したコンテナからイメージを生成

```bash
$ docker commit （コンテナID） イメージ名
```


### ユースケース

#### コンテナを起動し、コンテナ内でインタラクティブに実行、終了時に削除

```bash
$ docker -it --rm (イメージ)
```

.