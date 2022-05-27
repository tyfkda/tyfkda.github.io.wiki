macOS上で使用。

### 設定

  * サイドバーを右に表示： Cmd-, で設定を開き、"sidebar" と入力し、 "Workbench > Side Bar: Location" で "right" に変更する
  * ミニマップを非表示に： Cmd-, で設定を開き、"minimap" と入力し、 "Editor > Minimap: Enabled" のチェックを外す
  * インデント設定： Cmd-, で設定を開き、"indent" と入力し、 "Editor > Tab Size" で好みに変更する
    * "Editor > Detect Indentation" が設定されていると、自動的に判定される
  * 行末の空白をファイル保存時に削除： Cmd-, で設定を開き、"trim" と入力し、 "Files: Trim Trailing Whitespace" にチェックを入れる
  * ファイル末尾の空行をファイル保存時に削除： Cmd-, で設定を開き、 "trim" と入力し、 "Files: Trim Final Newlines" にチェックを入れる
  * ファイル最後の行が改行していない場合にファイル保存時に挿入する： Cmd-, で設定を開き、 "final" と入力し、 "Files: Insert Final Newlines" にチェックを入れる
  * 括弧の対応色付けを無効に: `"editor.bracketPairColorization.enabled": false`

  * サジェストをEnterキーで確定: `acceptSuggestionOnEnter`

### ショートカットキー

M: option (on Mac)

| 内容 | 操作 |
| ---- | ---- |
| プロジェクト中のファイルを選択 | Cmd+p で小窓を開いて、ファイル名を入力 |
| 設定を開く | Cmd+, |
| ヘッダとソースファイルの切り替え | M-o |
| 指定の行番号にジャンプ | C-g |
| 変数名のリネーム | F2 |
| 定義にジャンプ | F12 |

//
