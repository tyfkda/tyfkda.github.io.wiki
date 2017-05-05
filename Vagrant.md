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

//
