<https://www.vagrantup.com/>

## コマンド

### 起動

```sh
$ vagrant up
```

### 停止

```sh
$ vagrant halt
```

### プロビジョニングを（再度）行う

```sh
$ vagrant provision
```


## 設定ファイル(Vagrantfile)

### ネットワーク設定

```
   config.vm.network "private_network", ip: "192.168.33.10"
```

  * とりあえず `private_network` でIPアドレスを指定すれば当面動くっぽい

#### ゲストOS側で起動したウェブサービスをホストOS上のブラウザから見れるようにする

forwarded_port

```
  config.vm.network "forwarded_port", guest: 8000, host: 8000
```

とすると、ホストOSのブラウザで localhost:8000 にアクセスするとゲストOSの8000の内容が表示されるようになる。

  * `auto_correct: true` を指定すると、ホストのポートが埋まっている場合に自動的に別のポートを割り振る

//
