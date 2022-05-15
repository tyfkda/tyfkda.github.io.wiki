Home page: [TensorFlow](http://www.tensorflow.org/)

## 環境編

### インストール

CPU版はpipを使ってバイナリでインストールできる：[tensorflow - Git at Google](https://tensorflow.googlesource.com/tensorflow/)

GPUを使いたい場合にはソースからビルドする：[TensorFlow - Download and Setup](https://tensorflow.googlesource.com/tensorflow/+/master/tensorflow/g3doc/get_started/os_setup.md)


### 自分でビルド

ビルド済みのものを使っていたら「SSEが使えるけど有効になってない」という警告：

```
The TensorFlow library wasn't compiled to use SSE4.1 instructions, but these are available on your machine and could speed up CPU computations.
```

が出るので、自前でビルドしてみる。

[Python: Keras/TensorFlow の学習を CPU の拡張命令で高速化する (Mac OS X) - CUBE SUGAR CONTAINER](http://blog.amedama.jp/entry/2017/03/08/223308)

他にAVX2とFMAも有効に

```
$ bazel build -c opt --copt=-mavx --copt=-msse4.1 --copt=-msse4.2 --copt=-mavx2 --copt=-mfma //tensorflow/tools/pip_package:build_pip_package
```


### 動かすには

virtualenvでインストールして、

```sh
$ source ~/tensorflow/bin/activate
(tensorflow)
```

終了

```
$ deactivate
```

.