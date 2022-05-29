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
drive.mount('./drive')
```

`drive/MyDrive` 以下にGoogleDriveの内容が見えるようになる。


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
setInterval(()=>{console.log('interval'); document.querySelector("colab-connect-button").click()}, 60000 * 3)
```

コンソールを開かずに、ノートブックから呼び出せるように、ノートに記述：

```js
%%javascript
if (typeof connectionTimer === 'undefined') {
  connectionTimer = setInterval(()=>{console.log('interval'); document.querySelector("colab-connect-button").click()}, 60000 * 3)
}
```

#### 画像表示

`IPython.display`

```py
from PIL import Image, ImageDraw
im = Image.new('RGB', (512, 512))
draw = ImageDraw.Draw(im)
draw.rectangle((0, 0, 512, 512), fill=(0, 0, 255))
draw.ellipse((64, 64, 192, 192), fill=(255, 0, 0), outline=(0, 0, 0))
draw.line((500, 12, 12, 500), fill=(0, 255, 0), width=3)

from IPython.display import display
display(im)
```

#### UI要素表示

Jupyter widgetsが使える： [Layout and Styling of Jupyter widgets](https://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Styling.html)

```py
import ipywidgets as widgets
from IPython.display import display
button = widgets.Button(description="Click Me!")
output = widgets.Output()

button.on_click(on_button_clicked)
display(button, button, output)
```

#### １行テキスト入力

[Input_or_Output.ipynb - Colaboratory](https://colab.research.google.com/github/rajeshkumarkarra/Learn_Python/blob/updates/Input_or_Output.ipynb#scrollTo=P9AmKmQAbtna)

```py
string = str(input("enter your name"))
print(string)
```

#### 出力クリア

```py
from IPython.display import clear_output
clear_output()
```

そのセルの出力のみクリアされる。

#### SSHで接続できるようにする

[Google ColabでSSH接続する方法(まとめ) - Qiita](https://qiita.com/kujirahand/items/9796023a563c19eaf944)

ローカル準備：

  * cloudflareをインストールする

Colab側：

```py
!pip install colab_ssh --upgrade
from colab_ssh import launch_ssh_cloudflared, init_git_cloudflared
launch_ssh_cloudflared(password="PASSWORD") # パスワードは任意の文字列を指定する
```

  * セルを実行すると、最初に一回行う設定と、接続先URLが表示される
    * 最初の設定は、ローカルのSSHのconfigに指定する

ローカルから接続：

```sh
$ ssh xxxxx-yyyyy-zzzzz.trycloudflare.com
# 設定したパスワードを入力して接続
```

### 参考

  * [Google Colaboratoryを便利に使うためのTIPSまとめ - karaage. [からあげ]](https://karaage.hatenadiary.jp/entry/2018/12/17/073000)
  * [Google Colabの使い勝手を向上させる10の秘訣](https://webbigdata.jp/ai/post-7232)

.