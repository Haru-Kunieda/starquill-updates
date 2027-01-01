# Starquill

日本語の小説を書くための VS Code 拡張機能です。執筆、縦書き、構成ボード、分岐マップを一つの環境で使えます。

## Windows：簡単セットアップ

1. [Visual Studio Code](https://code.visualstudio.com/Download)（1.96以上）をインストールします。
2. [Starquill 1.8.3 Windowsセットアップ](https://github.com/Haru-Kunieda/starquill-updates/raw/main/Starquill-Windows-1.8.3-Setup.zip) をダウンロードし、ZIPをすべて展開します。
3. `Setup.cmd` をダブルクリックします。
4. 自分の執筆フォルダの信頼確認が表示された場合は、内容を確認して選択してください。

次回からはVS Code左側の羽ペンアイコン（書斎）またはデスクトップの「Starquill 執筆室」を開くだけで、執筆開始画面が表示されます。新規執筆または続きからを選べます。既存の標準執筆フォルダや原稿は保持します。

## macOS：導入

1. [Visual Studio Code](https://code.visualstudio.com/Download) をインストールします。
2. [Starquill 1.8.3 VSIX](https://github.com/Haru-Kunieda/starquill-updates/raw/main/Starquill-1.8.3.vsix) をダウンロードします。
3. VS Codeのコマンドパレット（⌘⇧P）から `Extensions: Install from VSIX...` を実行し、VSIXを選びます。
4. `Starquill: 執筆環境を作る` を実行して保存先を選択します。次からは左の羽ペンアイコンで前回の執筆室に戻れます。既存の作品があればそのワークスペースを開きます。

## 更新

書斎の「更新」、またはコマンドパレットの `Starquill: 更新を確認` から更新できます。新しいバージョンを起動時にも確認し、署名とSHA-256が一致した場合にのみ更新します。原稿を保存してから更新してください。追加テーマは本体とは別の拡張機能として保持されます。GitHubアカウントは本体の導入・更新には不要です。

## 1.8.3

- 左の羽ペンアイコンから既存の執筆室を別ウィンドウで直接開く機能
- WindowsとmacOS共通の執筆環境、テーマと設定を維持
- 人物制作は完成まで一時休止。既存の人物データは保持します。

## 配布ファイルのSHA-256

- VSIX: `32390f8d2260f226f4821dbd86914d3f08400045db97d54914b2faa5e7d72bb4`
- Windows ZIP: `bc3028c7c20462654c8b347ee647a6d65d67d4d2dea6bbb5ceb5cab5d9e02f04`

[旧版1.7.3](https://github.com/Haru-Kunieda/starquill-updates/raw/main/Starquill-1.7.3.vsix)
