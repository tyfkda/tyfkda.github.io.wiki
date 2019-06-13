### 複数のusingで名前がぶつかる場合の対処

例：

```cs
using System;
using UnityEngine;

  int r = Random.Range(n);  //<= System.Random と UnityEngine.Random で ambiguousエラー
```

解決法１：フルで指定する

```cs
  int r = UnityEngine.Random.Range(n);
```

解決法２：別途usingする

```cs
using Random = UnityEngine.Random;

  int r = Random.Range(n);
```

//
