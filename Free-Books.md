### Machine Learning

  * [Deep Learning](https://www.deeplearningbook.org/)/Ian Goodfellow and Yoshua Bengio and Aaron Courville
  * [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html), Richard S. Sutton and Andrew G. Barto

### CG

  * [An Introduction to Ray Tracing](http://www.realtimerendering.com/raytracing/An-Introduction-to-Ray-Tracing-The-Morgan-Kaufmann-Series-in-Computer-Graphics-.pdf)  ([Real-Time Rendering](http://www.realtimerendering.com/blog/an-introduction-to-ray-tracing-is-now-free-for-download/))
  * [Physically Based Rendering: From Theory to Implementation](http://www.pbr-book.org/)  ([Author's blog](https://pharr.org/matt/blog/2018/10/15/pbr-online.html))
  * [Ray Tracing in a weekend](https://drive.google.com/drive/u/0/folders/14yayBb9XiL16lmuhbYhhvea8mKUUK77W)  ([Real-Time Rendering](http://www.realtimerendering.com/blog/ray-tracing-monday/))
  * [Ray Tracing Gems \| SpringerLink](https://link.springer.com/book/10.1007/978-1-4842-4427-2)


### Compilers

  * [Crafting Interpreters](https://www.craftinginterpreters.com/), [Bob Nystrom](https://twitter.com/munificentbob)
    * Lox という独自言語を、構文木インタプリタ形式をJavaで(jlox)と、バイトコードバーチャルマシン形式をC(clox)の二通りで作成
    * LexやYaccは使わない（再帰下降法）
    * リポジトリ： <https://github.com/munificent/craftinginterpreters>
    * Lox言語：動的型付け、GC、クロージャ
      * クラス：クラスベース（not プロトタイプベース）、単一継承
    * ASTのノードを現すクラスはフィールドだけ持ちメソッドを持たない形で、コードにより生成。
    * [ビジターパターン](https://www.craftinginterpreters.com/representing-code.html#the-visitor-pattern)：クラスに機能のメソッドを実装するんじゃなく、機能ごとにクラスに対する処理を記述し、クラスにメソッドごとに訪問させてディスパッチ、見事。
    * VM: スタックベース
    * パーサのCバージョン：再帰下降法ではなく、Vaughan Pratt’s “top-down operator precedence parsing” というのを使っている
      * トークンの種類ごとに前置と中置の場合の処理と、演算子の優先をテーブル参照で処理する
      * 説明：[Pratt Parsers: Expression Parsing Made Easy – journal.stuffwithstuff.com](http://journal.stuffwithstuff.com/2011/03/19/pratt-parsers-expression-parsing-made-easy/),
        [How Desmos uses Pratt Parsers - Desmos Engineering](https://engineering.desmos.com/articles/pratt-parser/)
    * １パスで構文木を作らずに、バイトコードを逐次に出力する
    * ハッシュテーブル：オープンアドレス、linear probing、ハッシュ関数：[FNV-1a](http://www.isthe.com/chongo/tech/comp/fnv/)
    * クロージャの実装：[Upvalues](https://www.craftinginterpreters.com/closures.html#upvalues)
      * [Lua Closure Walkthough \| project log](https://jbush001.github.io/2017/01/12/lua-closure-walkthrough.html)
      * [Closures in Lua](https://pdfs.semanticscholar.org/73a2/e3c03f799956aa5a3188e4eb35c90977a471.pdf)
    * ガベージコレクション：マーク＆スイープ

    * pdf: [The Implementation of Lua 5.0](https://www.lua.org/doc/jucs05.pdf)
    * pdf: [Closures in Lua](https://pdfs.semanticscholar.org/73a2/e3c03f799956aa5a3188e4eb35c90977a471.pdf)
    * [Lua Closure Walkthough \| project log](https://jbush001.github.io/2017/01/12/lua-closure-walkthrough.html)

//
