日本語 | [English](Testing-and-Verification-English)

# テストと品質検証

確認日は2026年10月24日、対象はv0.81.7-ja.3、公開コミット`0871b7872bb9d043ff07acfaf62a3deb0eb6aef2`です。静的検査、単体試験、開発用E2E、製品GUI、実認証はそれぞれ別の証拠です。

## 公開版の検証母集団

| 検査 | 結果と範囲 |
| --- | --- |
| R11関連単体試験 | 88個の重複しないファイル・925テスト成功。過去の製品検証記録 |
| R12関連単体試験 | 7ファイル・34テスト成功。容量修正、ダイアログ失敗処理、開いたエディターの言語追従など |
| R12型検査 | 38 workspace成功 |
| i18n静的検査 | 27名前空間・英日各14,579キー。parity、空日本語、補間、静的に解決可能な参照欠落なし |
| 必須scripts | 158件中156成功・2失敗。下記Windows環境依存試験 |
| sandbox image試験 | 17件中15成功・2失敗。fixture作成時のEPERM |
| Package24 | ASAR 1,021ファイル、ZIP 1,911ファイルの対応とNative ABI・Worker・PE・LICENSE・公式更新無効化を確認 |

925と34を単純に足して新しい検証母集団とはしません。全体suiteの全件成功や全製品の固定英語0件は判定していません。静的動的候補651件とスコープ未確定382件も、不具合の件数ではありません。

## 製品GUIと実認証

R11では専用プロファイルで本番メール認証、IPv4 localhost callback、暗号化保存、再起動後のアカウント表示復元、通常ログアウトと未認証状態の保持を確認しました。NSISによる更新インストール・起動・通常アンインストール、監査対象の関連付けと既存設定の維持も確認しています。

R12は製品コード`bb7a7b2af7ef60f7df2d92157f45ca09e32a960e`からPackage24を再生成しました。日英切替、両言語での再起動保持、開いたエディターの入力案内、ローカルWikiの作成・名前変更・宛先フォーム、キャンセルと再表示、チャンクを遮断した場合の日本語エラー・閉じた後のsidebar保持、正常終了を確認しました。R12では最終NSISの実行、本番認証、remote team共有を再実行していません。認証コードがR11から不変であることを確認し、その履歴証拠を再利用しています。

## Windows環境依存4試験

1. 公開CLI fixtureのsymlink作成がEPERM。
2. commit hookの試験で`/bin/sh`を起動できずENOENT。
3. sandboxのsymlinkファイル拒否試験でfixture作成がEPERM。
4. sandboxのsymlink祖先ディレクトリ拒否試験でfixture作成がEPERM。

固定upstreamを同じWindowsホストで比較したR5・R8の証拠と、失敗位置・原因が一致しています。後者2件は拒否処理を試す前に止まるため、sandboxの拒否動作自体を検証できたとは扱いません。テスト削除・skip・期待値の緩和で成功に変更していません。

R12では通常pushの前段・容量・型検査を実行し、未到達の検査を個別実行しました。4件だけに限定した承認で公開pushを例外実行しています。今後のpushの一般的な免除ではなく、以下の公開後CI失敗とも別です。

## 公開後のGitHub Actions

対象コミットの現在の状態は[Actions一覧](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions?query=branch%3Amain)から参照できます。2026年10月24日に確認した結果は次のとおりです。

| 実行 | 結果 |
| --- | --- |
| [Android Build](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions/runs/40069697158) | success |
| [CI](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions/runs/40069697146) | failure |
| [iOS Transcript Tests](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions/runs/40069697221) | failure |
| [Build and Release Electron App](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions/runs/40069696574) | skipped |

公開後のCIとiOSの失敗は、このWiki初版の時点では未修正です。Windowsの4件へ含めて説明しません。Androidのビルド成功はAndroid実機検証の代わりではありません。

## 回帰判定の手順

実ログでファイル名・テスト名・エラーを固定し、同じ環境と依存条件で固定upstreamと比較します。差分がないファイルでも、呼び出し先や設定の変更で回帰することがあるため、それだけで本家由来と断定しません。修正は失敗を再現するテストを保ち、REDからGREENを記録します。

バンドル容量は同じビルド・gzip条件で全7エントリを測ります。R12のdocs-uiは92,295から89,138 bytesとなり、上限92,000を維持しました。容量だけで画面の動作を保証しないため、遅延フォームも製品GUIで確認します。

[制限事項](Compatibility-and-Limitations)・[ビルド](Building-from-Source)・[本家への追従](Following-Upstream)。
