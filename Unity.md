### フレームレートの指定

```csharp
    QualitySettings.vSyncCount = 0;
    Application.targetFrameRate = 60;
```

設定しないでデフォルトだとiOSでは30FPSになる。

### マルチタッチを無効にする

[Input.multiTouchEnabled](http://docs.unity3d.com/ScriptReference/Input-multiTouchEnabled.html)

```csharp
  Input.multiTouchEnabled = false;
```

### ダイナミックバッチング

  * 画面描画で何回Draw callが呼び出されているかは、GameのウィンドウのStatsを有効すると表示される情報のBatches, Saved by batchingで調べることができる

  * Edit > Project Settings > Dynamic Batching が有効になっていてもスプライトの描画がバッチ化されてない
  * まとめたい `GameObject` の `SpriteRenderer` の `sortingLayerName` を指定するとバッチ化された
    * スクリプトから設定する場合は `gameObject.GetComponent<SpriteRenderer>().sortingLayerName = "foobar"`;

### ログファイルの場所

  * ~/Library/Logs/Unity/Editor.log
  * <https://docs.unity3d.com/jp/current/Manual/LogFiles.html>


## 座標関連

### 回転行列（正規直交基底）からクォータニオンを計算

[Converting Matrix4x4 to Quaternion & Vector3 - Unity Answers](https://answers.unity.com/questions/11363/converting-matrix4x4-to-quaternion-vector3.html)

```cs
private static Quaternion QuaternionFromMatrix(Vector3 ax, Vector3 ay, Vector3 az) {
	// Adapted from: http://www.euclideanspace.com/maths/geometry/rotations/conversions/matrixToQuaternion/index.htm
	Quaternion q = new Quaternion();
	q.w = Mathf.Sqrt(Mathf.Max(0, 1 + ax.x + ay.y + az.z)) * 0.5f;
	q.x = Mathf.Sqrt(Mathf.Max(0, 1 + ax.x - ay.y - az.z)) * 0.5f; 
	q.y = Mathf.Sqrt(Mathf.Max(0, 1 - ax.x + ay.y - az.z)) * 0.5f; 
	q.z = Mathf.Sqrt(Mathf.Max(0, 1 - ax.x - ay.y + az.z)) * 0.5f; 
	q.x *= Mathf.Sign(q.x * (ay.z - az.y));
	q.y *= Mathf.Sign(q.y * (az.x - ax.z));
	q.z *= Mathf.Sign(q.z * (ax.y - ay.x));
	return q;
}
```

//
