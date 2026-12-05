## 実行前の条件

**判定　`needs_fix`（要修正1件、任意1件）**  
**対象ファイル**　[drafts/claude-code-action-least-privilege-review.md](drafts/claude-code-action-least-privilege-review.md)

### prerequisites-01（要修正）実測の対象PRと起動条件を明記する

第3節のYAML抜粋には、OAuthシークレットと投稿ジョブの書き込み権限が示されていますが、どのPRでこの構成を使ったかが読み取れません。実測ワークフローの13〜28行では、同一リポジトリ内のPRに `exp-` で始まるラベルが付いた場合にレビュージョブを起動します。44〜60行では、checkout前にPR番号とhead・baseのSHAをリポジトリ変数 `EXP_ALLOWLIST` と照合し、登録値がない場合や一致しない場合は処理を止めます。

第3節のYAML抜粋の直前に、次の説明を加えてください。

> 実測の対象は、同一リポジトリ内の実験用PRです。`exp-` で始まるラベルを付けるとレビュージョブが起動し、checkout前にPR番号とhead・baseのSHAを事前登録した値と照合します。

### prerequisites-02（任意）runnerとGoの設定を補う

冒頭の「対象と確認日」に「実行環境は `ubuntu-latest` で、Goは `actions/setup-go` を使い、`go.mod` の指定に従ってセットアップした」と加えると、`go test` や `go build` を実行できた前提が伝わります。根拠は実測ワークフローの28行と67〜69行です。

### 確認範囲と根拠

原稿には、Actionの版と固定SHA、Claude Codeの版、モデル、OAuthシークレット名、`github_token` の入力元、レビュー・投稿各ジョブの権限が記載されています。

2026-12-06に、ローカルリポジトリ `test-actions-go` のコミット `190e51fcaf6bd0ef395a418f1de1a69ce3c31097` にある `.github/workflows/review-exp.yml` を確認しました。外部URLは参照しておらず、公式資料と実測版の照合は未確認です。引き継いだ指摘はありません。