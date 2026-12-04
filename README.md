# kentiku

Minecraft 1.20.1 / Forge 47.4.28 向けのmod開発プロジェクトです。

## 1. 開発環境

- **Minecraft Forge MDK**: Minecraft 1.20.1 / Forge 47.4.28
- **Java 17**: 必須
- **Gradle**: `./gradlew` があるため個別導入は不要

## 2. コーディング

- **Javaソース**: `src/main/java/` に配置  
  クライアント専用処理（描画・キー入力など）と、サーバーでも動く処理は分けるのが一般的です。
- **リソース**: `src/main/resources/` に配置
  - `META-INF/mods.toml`: mod名・バージョン・依存関係を設定
  - `assets/`: テクスチャ・モデル・言語ファイルなど
  - `data/`: レシピなど
- **通信**: クライアントとサーバー間の通信にはバージョンを設定し、両方で統一する

## 3. 設定ファイル

- **gradle.properties**: Minecraft・Forgeのバージョン、modのID・名前・バージョンなどを一元管理
- **build.gradle**: Forge Gradleプラグインを使ったビルド手順を定義。`processResources` で `mods.toml` などの `${mod_id}` などを実際の値に置換し、.jarのマニフェスト情報も設定
- **settings.gradle**: プロジェクト名とプラグインの取得先を設定

## 4. アセットの生成

テクスチャや言語ファイルなどをスクリプトで生成する場合は、**生成スクリプトを実行し、生成物もコードと一緒にcommit**する。  
生成元とコードの数値の不一致を防ぐため、スクリプト側で数値を読み込み、食い違いがあれば処理を停止させる。

## 5. 手元での確認

- **構文チェック**: `javac` で明らかな文法エラーを確認できる（Minecraft本体のクラスがないため大半のエラーは検出できない）
- **プレビュー**: モデルのポーズなどは、ゲームを起動せずPythonやJavaのスクリプトで画像化して確認可能
- **ゲーム起動**:
  ```bash
  ./gradlew runClient   # クライアント
  ./gradlew runServer   # サーバー
  ```

## 6. Gitへの反映

```bash
git add .
git commit -m "メッセージ"
git push
```

`build/`・キャッシュ・一時ファイルなどの生成物は `.gitignore` で除外する。

## 7. GitHub Actionsによるビルド

pushを契機に、GitHub上で以下を自動実行する想定。

1. **チェックアウト**: リポジトリのコードを取得
2. **Javaの用意**: Java 17を導入
3. **Gradleの準備**: キャッシュを利用してMinecraft・Forgeなどの依存ライブラリを取得
4. **ビルド** (`./gradlew build`):
   - Javaコードを公式名（official mappings）でコンパイル
   - `mods.toml` などの記号を実際の値に置換
   - コンパイル結果とリソースをまとめて .jar を作成
   - **再マップ（reobfJar）**: 開発用の名前をゲーム用の名前に変換。ゲームで使用するのは変換後の .jar
5. **成果物の保存**: `build/libs/` 内の .jar を Actions の artifact として保存

失敗時は該当ステップのログにエラーが表示されるため、Actionsの実行結果が最終確認となる。

## 8. .jarの取得と使用

Actionsの実行結果画面から artifact の .jar をダウンロードする。  
ファイル名は `<mod_id>-<mod_version>.jar` 形式。

Forgeを導入したうえで、ゲームの `mods` フォルダに配置する。  
通信仕様を変更したmodは、サーバーとクライアントの両方に同じ版を導入する。

## 9. 公開

GitHubでリリース（タグ）を作成し、.jarを添付して配布する。  
事前に `mod_version` を上げてからタグを付けると、バージョンを識別しやすい。
