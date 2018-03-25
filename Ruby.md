## rbenv
バージョン管理切替

### インストール
gitから取ってくる：

```sh
$ git clone git://github.com/sstephenson/rbenv.git ~/.rbenv
$ mkdir -p ~/.rbenv/plugins
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
```

### パスを通す

```sh
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.profile
$ echo 'eval "$(rbenv init -)"' >> ~/.profile
$ source ~/.profile  # リロード
```

## Rubyをソースからコンパイル

### リポジトリ

<https://github.com/ruby/ruby>

IssueはRedmine: <https://bugs.ruby-lang.org/issues/>

### 必要なツール、ライブラリ等

  * gcc, autoconf, bison, libffi-dev libreadline-dev

### 手順

[rubyhackchallenge/2_mri_structure.md at master · ko1/rubyhackchallenge](https://github.com/ko1/rubyhackchallenge/blob/master/JA/2_mri_structure.md)

```sh
$ mkdir workdir
$ mkdir build
$ mkdir install
$ (clone source code to ruby director)
$ cd ruby
$ autoconf
$ cd ../build
$ ../ruby/configure --prefix=$PWD/../install  # インストール先を指定  # --enable-shared を指定すると、ext/ripperのビルドに失敗する
$ make -j
$ # インストール
$ make install-nodoc
```

（または本家の[How to compile and install](https://github.com/ruby/ruby#how-to-compile-and-install)を参考にする）


### ビルドしたRubyを使用する

```sh
$ rbenv global trunk
```

.