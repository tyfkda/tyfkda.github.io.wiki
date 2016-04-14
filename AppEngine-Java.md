* https://developers.google.com/appengine/docs/java/

### Entityのキーを取得する
* `Key key = entity.getKey()`
* `key.id` でIDが取得できる（ただしこれだと1からの連番）
* `KeyFactory.keyToString(key)` で、エンコードされたキーの文字列が取得できる
* 戻すには `KeyFactory.stringToKey(encodedKeyStr)`, `DatastoreServiceFactory.getDatastoreService().get(key)` でEntityの復元


## Blobstore
* でかいファイルをストアする
### アップロード時に、外のテキストのクエリパラメータが文字化けする
* フォームのcharsetに関係なく、iso-8859-1として扱われる模様。以下のようにしてUTF-8に変換する：
```java
    String content = req.getParameter("content");
    byte[] bytes = content.getBytes("iso-8859-1");
    content = new String(bytes, "UTF-8");
```

## Velocity
### UTF-8のテンプレートファイルを読み込む
* `Template template = Velocity.getTemplate("path/to/template.html", "UTF-8");`

.