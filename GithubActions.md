## 各Actionについて
### Test
プルリクエスト作成時にテストを行います。テストには `mysql` の準備も必要なため、以下のような手順となります。
```
1. ブランチをチェックアウト(サブモジュールも取得)
2. デフォルトで立ち上がっている mysql を終了
3. Docker で mysql を立ち上げる
4. ./gradlew build コマンドでテストを実行
```

### danger
`danger` は「実装とは関係のない指摘」を自動化してくれるツールです。
* big Pull Request
* WIP
* 静的コード解析

`Dangerfile` で設定しています。  
参考 - [DANGER](https://danger.systems/ruby/)

### SchemaSpy
[SchemaSpy](https://github.com/schemaspy/schemaspy)は、`DB` のテーブルからカラム一覧や `ER` 図などのドキュメントを `html` で作成してくれるツールです。  
DB定義の変更時に実行されます。  
ここで作成したファイルをschemaフォルダに格納しています。手順としては以下のようになっています。
```
1. デフォルトで立ち上がっている mysql を終了
2. Docker で mysql を立ち上げる
3. SchemaSpy の Docker イメージを使用してファイルをビルド
4. schemaフォルダに生成されたファイルを保存
```