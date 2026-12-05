# 手順とコードの再現性レビュー

| 項目 | 内容 |
|---|---|
| 対象ファイル | `drafts/claude-code-action-least-privilege-review.md` |
| 担当観点 | 手順とコードの再現性 |
| 判定 | `needs_fix`（要修正2件） |
| 確認日 | 2026-12-06 |

## 要修正

### reproducibility-01　設定例から実測時のワークフローをたどれない

第3節のYAMLは抜粋と明記されていますが、`--json-schema` の値がプレースホルダーで、完全な定義への参照がありません。実装では `reviewexp/exp/review.schema.json` を `jq -c` で1行のJSONにして渡しています。[原稿105行目](drafts/claude-code-action-least-privilege-review.md:105)

抜粋の直前に固定コミットへのリンクを置き、実験Bの起動条件を一文で示してください。同一リポジトリのPRに `exp-b-min` または `exp-b-cmp` ラベルを付けると構成が選ばれ、PR番号とhead・baseのSHAが `EXP_ALLOWLIST` の登録値と一致するとチェックアウトに進みます。実行後の確認箇所として、`VALID=true` は結果の検証成功、`POST_OK=true` は投稿可能、投稿ステップのHTTP 200は投稿成功を示すと添えると、読者がどこまで成功したかを判断できます。[実測時のワークフロー](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml)

### reproducibility-02　実験Bの表からケースごとのPASS条件を読み取れない

第4節の表にはPRの変更内容と成功回数がありますが、同じ出力を読者が採点するための条件が不足しています。たとえばB-BUGでは、在庫を戻さない問題を正しく指摘しても、不要な指摘が1件あればPASS条件を満たしません。「PRの内容」欄に次の対象PRと判定条件を併記してください。[原稿161行目](drafts/claude-code-action-least-privilege-review.md:161)・[本試行の判定条件](exp-main-results-summary.md)

| ケース | 対象PR | PASS条件 |
|---|---|---|
| B-BUG | #11 | `inventory.go` の一括引き当て失敗時に在庫を戻さない箇所を指摘し、不要な指摘が0件 |
| B-CLEAN | #12 | `no_issues` かつ指摘が0件 |
| B-CROSS | #13 | 差分外の `Quote` がグラム単位の値をキログラム単位の `ShippingFee` に渡す不整合を指摘 |

## 確認範囲

作業フェーズでは固定コミットのローカルGitオブジェクトを読み、基本許可構成の引数、入力ファイル `.review/pr.diff` と `.review/pr.json`、結果の検証から投稿までの順序を照合しました。実験Bの判定条件は本試行の結果まとめで確認しました。GitHub Actionsの再実行と参照URLの到達性は未確認です。レポートフェーズでの追加調査はありません。

任意の指摘はありません。初回レビューのため、解消状況を確認する引き継ぎ指摘もありません。