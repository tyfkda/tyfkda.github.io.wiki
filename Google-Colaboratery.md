### Tips

#### TensorFlowのバージョン指定

```sh
%tensorflow_version 1.x
```

#### ファイルをローカルからアップロード

```py
from google.colab import files
uploaded = files.upload()
```

#### ファイルをローカルにダウンロード

```py
#from google.colab import files
files.download('./model/best.h5')
```

#### Google Driveをマウントする

```
from google.colab import drive
drive.mount('/content/drive')
```

#### Google Driveのファイルをダウンロード

[Google ColabでGoogle driveの公開ファイルを直接ダウンロードする方法 - Qiita](https://qiita.com/jun40vn/items/66fff06abe48e01e23e3)

```py
import gdown
gdown.download('https://drive.google.com/uc?id=1vcxH6JOtwh_-FoZ8SNXYlHF9qCi3YoDH', 'food_101.zip', quiet=False)
! unzip food_101.zip
```

  * id をURLなどから特定して書き換えること

#### 切断防止

[Google Colabの使い勝手を向上させる10の秘訣](https://webbigdata.jp/ai/post-7232)

```js
setInterval(()=>{console.log('interval'); document.querySelector("colab-connect-button").click()}, 60000)
```

#### １行テキスト入力

[Input_or_Output.ipynb - Colaboratory](https://colab.research.google.com/github/rajeshkumarkarra/Learn_Python/blob/updates/Input_or_Output.ipynb#scrollTo=P9AmKmQAbtna)

```py
string = str(input("enter your name"))
print(string)
```

### 参考

  * [Google Colaboratoryを便利に使うためのTIPSまとめ - karaage. [からあげ]](https://karaage.hatenadiary.jp/entry/2018/12/17/073000)
  * [Google Colabの使い勝手を向上させる10の秘訣](https://webbigdata.jp/ai/post-7232)

.