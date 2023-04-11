## Python Tips

  * `map`: 内包表記を使うのがいいかも　`[x * x for x in a]`
  * `filter`: 内包表記を使うのがいいかも　`[x * x for x in a if x % 3 == 0]`
  * `reduce`

### リスト関連

#### 要素追加

```py
a.append(x)
```

#### リスト同士の連結

```py
a.extend(b)  # aにbが連結される、bはそのまま
```

#### 最後の要素

```py
a[-1]
```

#### 部分リスト（スライス）

```py
a[start: end]  # endは含まず
```

#### `for-in` でインデクスも使いたい

```py
for i, x in enumerate(ls):
    print(i, x)
```

#### リストの要素同士の組み合わせ

```py
import itertools
pairs = itertools.combinations(a, 2)
```


### ダメなところ

  * `switch` 文はない！


### Idioms

.
