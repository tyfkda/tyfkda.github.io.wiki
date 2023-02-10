### TODO

  * [ ] HUD (UMG)
  * [ ] C++/Blueprint


### 操作

#### ショートカットキー


### HUD

  * コンテンツブラウザ内で右クリック＞ユーザーインターフェース＞ウィジェットブループリント＞Widget_HUD を作成
    * キャンバスパネルを配置して、その中にいろい置く
  * 「＋追加」＞ブループリントクラス＞すべてのクラスから「HUD」を選択して作る
    * イベントグラフのBegin Playから引っ張って、「Create Widget」
    * それを「Add to Viewport」につなぐ、Return Valueをターゲットにつなぐ
  * ウィジェットブループリントの各表示内容は、「バインド」で自動的に反映させられる


## C++

  * .NET Core 3.1.0 をインストールする：Visual Studio 2019 のコンポーネント追加でチェックする
  * 他にもなにかインストールする必要があった記憶

  * https://docs.unrealengine.com/4.27/ja/ProgrammingAndScripting/ProgrammingWithCPP/
  * https://docs.unrealengine.com/4.27/ja/ProgrammingAndScripting/GameplayArchitecture/Classes/
  * チュートリアル：
    * https://docs.unrealengine.com/5.0/ja/unreal-engine-cpp-quick-start/

  * 作成したActorを継承するクラスはヘッダからgeneratedをインクルードする必要がある。

### こまごま

#### ホットリロード

  * 有効だとコンパイルが遅い？開始されるまでに分単位で待ちが発生する
  * 無効にするには「エディタの環境設定＞一般＞ライブコーディング＞ライブコーディングの有効化」、または「コンパイルオプションメニュー（３つの点々アイコン）＞ライブコーディングの有効化」のチェックを外す
    * 体感で、分単位でかかっていたものが、オフにすると10秒程度になる
    * エディタ起動一発目は変わらず遅い…
  * 再度有効にしてみるとビルドができなくなった：Unable to delete hot-reload file


#### クラスにつけるアトリビュート

`UCLASS`

```cpp
UCLASS(config=Game)
class AFooBar: public ACharacter {
    ...
```

#### お約束

`GENERATED_BODY()` をクラス定義の頭に配置する：

```cpp
class AFooBar: public ACharacter {
    GENERATED_BODY();
```

#### クラスのメンバにつけるアトリビュート

```cpp
class AFooBar : Public ACharacter {
    ...
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, ...)
    class USpringArmComponent* CameraBoom;
    ...
```

#### Tickを実装

https://forums.unrealengine.com/t/how-can-i-properly-override-c-tick-event-in-blueprint/298200

`AActor` クラスで定義されている `Tick` メソッドをオーバーライドし、実装する：

```cpp
    virtual void Tick(float DeltaSeconds) override;
```

メソッド内で親クラスの `Tick` を呼び出してやる。

```cpp
void AFooBar::Tick(float DeltaSeconds) {
    Super::Tick(DeltaSeconds);
    ...
```

関係しそうなこと：
  * [`PrimaryActorTick`](https://docs.unrealengine.com/latest/INT/API/Runtime/Engine/Engine/FTickFunction/).[`bCanEverTick`](https://docs.unrealengine.com/latest/INT/API/Runtime/Engine/Engine/FTickFunction/bCanEverTick/)` = true;`
  * `PrimaryActorTick`.[`bStartWithTickEnabled`](https://docs.unrealengine.com/latest/INT/API/Runtime/Core/HAL/uint8/)` = true;`
  * `AActor::`[`SetActorTickEnabled`](https://docs.unrealengine.com/latest/INT/API/Runtime/Engine/GameFramework/AActor/SetActorTickEnabled/)`(true)`

#### ログ出力

```cpp
    UE_LOG(LogTemp, Log, TEXT("Hello"));
```

  * カテゴリ名： `LogTemp`, ...
  * Verbosity： `ELogVerbosity::Type`: `Log`, `Warning`, `Error`, `Fatal`, `Verbose`

##### FStringからTCHAR*への変換

デリファレンス(`*`)する：

```cpp
    FString s = ...;
    UE_LOG(LogTemp, Log, TEXT("Hello: %s"), *s);
```

#### 画面にテスト文字列出力（Blueprintのprint string相当）

```cpp
    GEngine->AddOnScreenDebugMessage(-1, 0.5f, FColor::Cyan, FString::Printf(TEXT("Tick: %.3f"), DeltaSeconds));
```

#### クラスの削除

  * コンテンツブラウザからは削除できない
  * VisualStudioなどから削除（ファイル自体も）
  * UnrealEngineを再起動
    * 残ってたらクリーン、リビルドが必要…

#### アクターのスポーン（生成）

  * [UE5/UE4 C++でアクター（Actor）をスポーン（Spawn）する（LoadSynchronous、FSoftObjectPath、SpawnActor）](http://kagring.blog.fc2.com/blog-entry-672.html)

#### 新規作成したGameModeBaseを使用しようとするとエラー

```
unreal c++ LogSpawn: Warning: Login failed: Failed to spawn player controller, GameSession is null
```

`InitGame` の頭で親クラスのメソッドを呼び出す必要がある：

```cpp
void AMyGameModeBase::InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage) {
    AGameModeBase::InitGame(MapName, Options, ErrorMessage);  // <= これを追加する
    ....
```

//
