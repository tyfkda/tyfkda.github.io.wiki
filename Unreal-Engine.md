### TODO

  * [ ] HUD (UMG)
  * [ ] C++/Blueprint


### 操作

#### ショートカットキー


### C++

  * https://docs.unrealengine.com/4.27/ja/ProgrammingAndScripting/GameplayArchitecture/Classes/

  * 作成したActorを継承するクラスはヘッダからgeneratedをインクルードする必要がある。

#### クラスにつけるアトリビュート

```cpp
UCLASS(config=Game)
class ACppTestCharacter : public ACharacter {...}
```

#### クラスの頭に配置する

`GENERATED_BODY()`

#### クラスのメンバにつけるアトリビュート

```cpp
class ACppTestCharacter : public ACharacter {
    ...
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, ...)
    class USpringArmComponent* CameraBoom;
    ...
```


//
