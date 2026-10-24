日本語 | [English](Development-History-English)

# 開発履歴

この履歴は公開タグと検証記録を根拠とする概要です。過去の作業番号はRelease番号ではありません。公開版のソース・配布物と、途中の検証用パッケージを区別します。

## 日本語化の開始と保全（R1〜R4）

旧v0.71.2を基に、Electronのメニューと設定、Runtimeの共通UIへ日本語表示を接続しました。`uiLanguage`と共通資源を導入し、ファイル管理・セッション・トラッカー・ダイアログなどへ広げました。その後、v0.81.7を対象として既存の日本語化を保持し、未コミット成果とテストを含めて保全・監査しました。各中間パッケージを正式配布したわけではありません。

## ソース限定の公開（R5）

[v0.81.7-ja.1](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.1)はソース限定Prereleaseとして公開しました。Windowsバイナリのインストール・認証検証が揃っていなかったため、生成しただけの実行ファイルを配布しませんでした。公式版と異なる識別子、公式更新無効化、localhost認証を採用しています。

## 本家更新の統合と次のソース版（R6〜R8）

固定upstream`e14ddf383a8dbb40e511fc2c2ea50273d08e3579`までの変更を統合し、新機能・i18n資源・Wiki遅延ロードを検証しました。[v0.81.7-ja.2](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.2)もソース限定です。ローカルWikiの静的出力と言語指定、バックアップ衝突時の保護などを含みます。

## Windows製品ビルドと実機確認（R9〜R11）

製品版でAbout・設定・チュートリアル・認証通知などに残る英文を調べ、日本語接続と回帰試験を追加しました。SQLite Workerが外側のNode.jsモジュール設定や配置に影響される問題には、Workerの配置・形式・リソース検査を整えました。開発用Electronで動くことと、パッケージで動くことを分けて扱っています。

R11のPackage21では、通常Windows製品ビルドの日英切替と再起動保持、更新インストール・アンインストール、メール本番認証、暗号化保存、アカウント表示の復元、通常ログアウトを確認しました。関連88ファイル925テストはこの段階の検証記録です。

## 初期容量と公開版（R12）

正式リリース準備時にdocs-uiが92,295 gzip bytesとなり、92,000の上限を超過しました。R11からR12の文書変更へ無条件に原因を帰属せず、初期依存の境界を調べ、作成・名前変更フォームと宛先依存を必要時ロードへ移しました。

ロード失敗時にワークスペースを失わないエラー境界、空エディターの入力案内の翻訳、独立Reactルートの言語スナップショット問題も修正しました。最終docs-uiは89,138 bytesです。38 workspace型検査と関連34テストを実施し、Package24を再生成して日英GUI・フォーム・失敗通知・正常終了を確認しました。

2026年10月24日、[v0.81.7-ja.3](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.3)をWindows x64向けの未署名正式Releaseとして公開しました。NSIS、ポータブルZIP、対応ソースZIP、SHA256SUMSを提供しています。公開コミットは`0871b7872bb9d043ff07acfaf62a3deb0eb6aef2`です。

公開後のCI・iOSテスト失敗は[品質検証](Testing-and-Verification)に別記しています。履歴上の成功を、公開後CIの成功に読み替えません。各版の詳細と未検証範囲は[Release Notes](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/blob/v0.81.7-ja.3/RELEASE_NOTES_v0.81.7-ja.3.md)を参照してください。
