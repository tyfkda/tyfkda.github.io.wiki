Pythonで行列計算させるのに[NumPy](http://www.numpy.org/)を使ってみたメモ。

## import
```py
import numpy as np
```

などとして使う

### 行列
```py
np.matrix([[1, 2, 3],
           [4, 5, 6]])
```

* `np.matrix`に二重配列を渡すことで行列を生成できる

### 行列の乗算

* `np.matrix`で作った行列であれば `a * b` で行列の乗算が計算できる
* `np.array`で作った配列だと、 `a * b` は要素ごとの乗算になる。行列の乗算をするには `np.dot(a, b)` とする必要がある

```py
# 行列の乗算の例
ma = np.matrix([[1,2], [3,4]])
mb = np.matrix([[11,12], [21,22]])
ma * mb     # matrix([[ 53,  56],
            #         [117, 124]])
            # ma.dot(mb) も同じ

# 配列の乗算の例
aa = np.array([[1,2], [3,4]])
ab = np.array([[11,12], [21,22]])
aa * ab     # array([[11, 24],
            #        [63, 88]])
aa.dot(ab)  # array([[ 53,  56],
            #        [117, 124]])
```

### 転置
```py
np.transpose(m)
```

または

```py
m.T
```

### １マトリクス
`np.ones((r, c))`

### 列ベクトルの取り出し
```py
m[:, c]
```

### マトリクスの連結
縦または横に連結するには、`np.vstack`や`np.hstack`を使う

### 乱数で初期化したマトリクスを生成
`np.random.random((r, c))`

### 連立方程式を解く

連立方程式 $Ax = b$ を解くには

```py
x = np.solve(A, b)
```

### 値の大きい要素n個のインデクスを取り出す

[numpy.argpartition](http://docs.scipy.org/doc/numpy/reference/generated/numpy.argpartition.html)（インデクス）を使う：

```py
a = np.array([0.3, 0.1, 0.4, 0.2, 0.5])
n = 3
indices = np.argpartition(-a, n - 1)[:n]  # -aで降順に
#=> indices = array([4, 2, 0])
```

  * 先頭から`n`個に小さい要素が得られるが、ソートはされていない

ソートするには、値と組み合わせたリストにしてソート：

```py
values = a[indices]  #=> array([ 0.5,  0.4,  0.3])
# 値とインデクスの降順のリストに変換
result = np.array([values, indices]).transpose().tolist()
list.sort(result, reverse=True)
#=> result = [[0.5, 4.0], [0.4, 2.0], [0.3, 0.0]]
```


### 参考

  * [私訳「暫定的 NumPy チュートリアル」 - naoya_t@hatenablog](http://naoyat.hatenablog.jp/entry/2011/12/29/021414)
  * [数式をnumpyに落としこむコツ](http://www.slideshare.net/shuyo/numpy-9704562)
