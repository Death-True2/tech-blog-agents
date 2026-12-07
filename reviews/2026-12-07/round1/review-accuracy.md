# 技術的な正確さのレビュー

| 項目 | 結果 |
|---|---|
| 対象ファイル | [drafts/claude-code-action-least-privilege-review.md](drafts/claude-code-action-least-privilege-review.md) |
| 担当観点 | 技術的な正確さ |
| 判定 | **`needs_fix`**。前回の要修正3件のうち2件は解消。残る1件は `permissions` の省略時の説明 |
| 公式資料の確認日 | 2026-12-07 |

## 要修正

**`accuracy-03`（引き継ぎ・一部未解消）原稿52行。** 「個別に権限を指定すると、列挙しなかった権限は `none`」は正確です。続く「省略時はリポジトリなどの既定設定」は、どの階層で省略した場合かを特定していません。たとえば、原稿108行のようにワークフロー全体に `permissions: {}` を設定すると、ジョブ側で `permissions` を省略したジョブにも `{}` が適用されます。[GitHub公式の権限計算](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#how-permissions-are-calculated-for-a-workflow-job)

52行の括弧内は「ジョブ側で省略するとワークフロー全体の設定を引き継ぐ。両方で省略するとリポジトリなどの既定設定が出発点」としてください。

## 解消した引き継ぎ指摘

- **`accuracy-01`（90・149行）** 図2は `Read`・`Glob`・`Grep` を基本構成で事前許可したツールとして示し、本文はPRへの投稿権限とランナー上のファイル変更を区別しています。実験Bの両構成で `--tools` を省略した実装と一致します。[実測ワークフローの引数設定](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L75-L96)
- **`accuracy-02`（57行）** auto modeではワークスペース内の読み取りとファイル編集は確認なしで進み、それ以外で許可ルールが扱わない呼び出しを安全性レビューが判断する、という記述は実測版の仕様と一致します。[Action v1.0.286のPermission mode](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#permission-mode)

## 任意の指摘

**`accuracy-04`（67行）** A-ALLOW-OFFの「事前許可なし」を「`go test` の事前許可なし」とすると、ON/OFFの違いが明確になります。`Read`・`Glob`・`Grep` は両条件で事前許可されています。[実測ワークフローの条件分岐](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L75-L86)

## 実測との照合と確認範囲

実験Aのautoは1回の観察、HTTP 403も別PR・別ワークフローでの1回の観察として記載され、実測記録と一致します。実験Bでは3ケース×2構成のそれぞれで、3回とも事前の指摘条件を満たしました。B-CROSSでは単位不整合を6回とも指摘し、既存テストに関する説明も6回とも誤っていました。テスト実行を追加許可した9試行ではBashの呼び出し・拒否がともに0回で、「テスト実行の効果は未測定」という結論は妥当です。[承認済みの本試行集計](exp-main-results-summary.md)

Claude Codeの現行資料では、`--allowedTools` が呼び出しを事前許可し、`--tools` が提供する組み込みツールを指定すること、`dontAsk` でも確認不要な読み取りは実行できることを確認しました。これらは更新される資料で、2.1.330当時の文面との一致は未確認です。原稿187行にこの制約が明記されています。[CLI reference](https://code.claude.com/docs/en/cli-reference)、[Permissions](https://code.claude.com/docs/en/permissions)