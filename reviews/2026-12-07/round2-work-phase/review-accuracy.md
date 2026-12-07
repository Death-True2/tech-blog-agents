<!-- 2回目のレビュー（iteration 3）の作業フェーズの出力を、TAKT のセッションログから抜き出したもの。この後のレポートフェーズは Codex の利用上限で中断したため、正式なレポートファイルは作られていない。 -->

## 技術的な正確さ

**判定は `approved` です。** [保存済みの原稿](drafts/claude-code-action-least-privilege-review.md)を再確認しました。前回の要修正 `accuracy-03` と任意の `accuracy-04` はともに解消しており、新たな指摘はありません。公式資料の確認日は2026-12-07です。

| 引き継いだ指摘 | 状態 | 確認結果 |
|---|---|---|
| `accuracy-01`（90・149行） | 解消 | 図2は `Read`・`Glob`・`Grep` を基本構成で事前許可したツールとして示しています。本文はPRへの投稿権限とランナー上のファイル変更を区別しており、実験Bの両構成で `--tools` を省略した実装と一致します。[実測ワークフロー](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L75-L96) |
| `accuracy-02`（57行） | 解消 | auto modeではワークスペース内の読み取りと編集は確認なしで進み、それ以外で許可ルールが扱わない呼び出しを安全性レビューが判断する、という説明は実測版の仕様と一致します。[Action v1.0.286のPermission mode](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#permission-mode) |
| `accuracy-03`（52行） | 解消 | ジョブ側で `permissions` を省略するとワークフロー全体の設定を引き継ぎ、両方で省略するとリポジトリなどの既定設定が出発点になる、と明記されました。GitHub公式の権限計算の順序と一致します。[GitHub Actionsの権限計算](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#how-permissions-are-calculated-for-a-workflow-job) |
| `accuracy-04`（67行、任意） | 解消 | A-ALLOW-OFFの条件が「`go test` の事前許可なし」に改まりました。ON/OFFともに `Read,Glob,Grep` を事前許可し、ONだけに `Bash(go test *)` を加えた実装を正確に表しています。[実測ワークフローの条件分岐](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L74-L85) |

104行に追記された照合手順も実測記録と一致します。ラベル付与前にはワークフローの外でPRのhead SHAと変更ファイル一覧を確認し、起動後はcheckout前にPR番号とhead・baseのSHAを `EXP_ALLOWLIST` と照合しています。[ラベル付与の実測記録](exp-stage3-notes.md:17)、[checkout前の照合処理](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L44-L62)

原稿は引き続き、実験BのPASSを事前に定めた指摘条件の達成回数として扱い、テスト実行の効果を未測定としています。Claude CodeのCLI・Permissions資料は更新されるため、2.1.330当時の文面との一致は未確認です。この制約は原稿187行に明記されています。
