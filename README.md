# Starquill

日本語の小説を書くための VS Code 拡張機能です。執筆、縦書き、構成ボード、人物図鑑、分岐マップを一つの環境で使えます。

## Windows：簡単セットアップ

1. [Visual Studio Code](https://code.visualstudio.com/Download)（1.96以上）をインストールします。
2. [Starquill 1.8.0 Windowsセットアップ](https://github.com/Haru-Kunieda/starquill-updates/raw/main/Starquill-Windows-1.8.0-Setup.zip) をダウンロードし、ZIPをすべて展開します。
3. `Setup.cmd` をダブルクリックします。
4. 自分の執筆フォルダの信頼確認が表示された場合は、内容を確認して選択してください。

次回からはデスクトップの「Starquill 執筆室」を開くだけで、執筆開始画面が表示されます。新規執筆・続きから・人物から作る、のいずれかを選べます。既存の標準執筆フォルダや原稿は保持します。

## macOS：導入

1. [Visual Studio Code](https://code.visualstudio.com/Download) をインストールします。
2. [Starquill 1.8.0 VSIX](https://github.com/Haru-Kunieda/starquill-updates/raw/main/Starquill-1.8.0.vsix) をダウンロードします。
3. VS Codeのコマンドパレット（⌘⇧P）から `Extensions: Install from VSIX...` を実行し、VSIXを選びます。
4. `Starquill: 執筆環境を作る` を実行して保存先を選択します。次からは作成済みの `Starquill.code-workspace` を開いてください。既存の作品があればそのワークスペースを開きます。

## 更新

書斎の「更新」、またはコマンドパレットの `Starquill: 更新を確認` から更新できます。新しいバージョンを起動時にも確認し、署名とSHA-256が一致した場合にのみ更新します。原稿を保存してから更新してください。追加テーマは本体とは別の拡張機能として保持されます。GitHubアカウントは本体の導入・更新には不要です。

## 1.8.0

- イラスト式の人物制作、外見のプリセット、内面のタグ
- 人物情報に応じたプロンプトの自動入力
- Windowsの新しい簡単セットアップ、既存原稿・設定を保持する再実行

AIによる画像生成は別途公式Codexまたは対応ローカルAI環境が必要です。執筆機能はAIなしで使えます。

## 配布ファイルのSHA-256

- VSIX: `3e0a9fe814e768c03fa5cc6e7c3e182cfad79a9b9c26eafa22e1c1b89fa83e4a`
- Windows ZIP: `800f4219b4670b9280494bbcb525b33b0ca2f55010800826a7db5cb02bb39748`

[旧版1.7.3](https://github.com/Haru-Kunieda/starquill-updates/raw/main/Starquill-1.7.3.vsix)
