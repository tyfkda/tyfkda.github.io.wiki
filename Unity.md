## フレームレートの指定

```csharp
    QualitySettings.vSyncCount = 0;
    Application.targetFrameRate = 60;
```

設定しないでデフォルトだとiOSでは30FPSになる。

## マルチタッチを無効にする

[Input.multiTouchEnabled](http://docs.unity3d.com/ScriptReference/Input-multiTouchEnabled.html)

```csharp
  Input.multiTouchEnabled = false;
```

## ダイナミックバッチング

  * 画面描画で何回Draw callが呼び出されているかは、GameのウィンドウのStatsを有効すると表示される情報のBatches, Saved by batchingで調べることができる

  * Edit > Project Settings > Dynamic Batching が有効になっていてもスプライトの描画がバッチ化されてない
  * まとめたい `GameObject` の `SpriteRenderer` の `sortingLayerName` を指定するとバッチ化された
    * スクリプトから設定する場合は `gameObject.GetComponent<SpriteRenderer>().sortingLayerName = "foobar"`;
