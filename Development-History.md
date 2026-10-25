日本語 | [English](Development-History-English)

# 開発履歴

公開版の配布物と対象ソースは、各Releaseとタグで確認できます。

## v0.81.7-ja.1

[ソース限定Prerelease](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.1)として公開しました。デスクトップUIの日本語表示、表示言語設定、公式版と異なるWindows識別子、公式更新の無効化、localhost認証を含みます。Windowsバイナリは提供していません。

## v0.81.7-ja.2

[次のソース限定Prerelease](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.2)では、固定upstream `e14ddf383a8dbb40e511fc2c2ea50273d08e3579`までの変更を統合しました。ローカルWikiの静的出力と言語指定、バックアップ衝突時の保護などを含みます。

## v0.81.7-ja.3

2026年10月24日に[Windows x64向け正式版](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.3)を公開しました。未署名NSIS、ポータブルZIP、対応ソースZIPとSHA256SUMSを提供しています。タグのコミットは`0871b7872bb9d043ff07acfaf62a3deb0eb6aef2`です。

About・設定・チュートリアル・認証通知などの日本語表示、Windows Workerの配置とリソース検査、暗号化保存とログアウト競合対策を含みます。作成・名前変更フォームは必要時ロードとし、読み込み失敗をダイアログ内で扱います。独立したエディタールートも表示言語の変更へ追従します。

認証・インストールを確認した先行製品ビルドと、再生成した最終配布ビルドの検証範囲は[リリースノート](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/blob/v0.81.7-ja.3/RELEASE_NOTES_v0.81.7-ja.3.md)に記録しています。公開後のCI失敗と開発ブランチでの対応は[テストと品質検証](Testing-and-Verification)を参照してください。

## 開発ブランチ

[本家v0.82.1の固定コミット](https://github.com/nimbalyst/nimbalyst/commit/583ae0244dae266667be579733d6c571fd74e037)を取り込んだソースは、[開発ブランチ](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/tree/codex/r14-release-candidate-0821)で検証しています。現在の正式配布版は引き続きv0.81.7-ja.3です。
