# 出典と検証状況のレビュー

| 項目 | 結果 |
|---|---|
| 対象ファイル | [drafts/claude-code-action-least-privilege-review.md](drafts/claude-code-action-least-privilege-review.md) |
| 担当観点 | 出典と検証状況 |
| 判定 | **`approved`** |
| 新規の指摘 | 要修正0件、任意0件 |
| 引き継いだ指摘 | 要修正3件、任意1件のすべてが解消 |
| 外部資料の確認日 | 原稿では2026-12-06。今回のレビューでは2026-12-07に再確認 |

## 引き継いだ指摘の解消状況

| 識別子 | 状況 | 該当箇所と確認結果 |
|---|---|---|
| `sources-01` | 解消 | 52行は、`permissions` で個別に権限を指定すると未列挙の権限が `none` になり、設定自体を省略すると既定設定が適用される、と書き分けている。[GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions) |
| `sources-02` | 解消 | 57行のauto modeの説明は実測版の仕様と一致する。ワークスペース内の読み取りとファイル編集は確認なしで進み、それ以外で許可ルールが扱わない呼び出しが安全性レビューの対象になる。57・188行とも実測版のコミットを参照している。[v1.0.286の usage.md](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#permission-mode)、[同版の security.md](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/security.md#auto-mode-is-a-review-not-a-boundary) |
| `sources-03` | 解消 | 11行に、ジョブの `permissions` の効果を確かめるため `github_token` を明示したとある。固定版の入力表がこの入力を独自のGitHub App向けに案内していることも併記した。119行の `${{ github.token }}` は実測ワークフロー149行と一致する。[固定版の入力表](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#inputs)、[実測ワークフロー149行](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L149) |
| `sources-04` | 解消（任意） | 104・189行に実測ワークフローの固定リンクがある。図2の `structured_output` は、同じコミットで `execution_file` 内の成功結果から抽出している。[実測ワークフロー177〜198行](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L177-L198) |

## 実測記録との照合

- **実験A（62〜74行）**　7試行の条件と結果は承認済み集計に一致する。A-MODE-AUTOで確認できたのは `go build` が1回実行され、拒否の記録がなかったことまでで、許可の内部理由は未確認と明記している。読み取り権限でのHTTP 403も、別PR・別ワークフローでの事前確認1回として扱っている。[本試行の集計](exp-main-results-summary.md)
- **実験B（160〜170行）**　18試行のPASSは、事前に定めた指摘条件を満たした回数として集計している。B-CROSSでは6回とも単位不整合を指摘し、同じ6回すべてで既存テストについて根拠欄に誤りがあった。追加許可の9試行も、Read 27回、Grep 6回、構造化出力9回、Bashの呼び出し・拒否各0回で集計と一致する。テスト実行の効果は未測定で、構成の優劣・同等性・検出率は結論の範囲外としている。[本試行の集計](exp-main-results-summary.md)
- **予備実験（142・149行）**　テストプロセスの環境変数に `GITHUB_TOKEN` が存在したことと、`--tools` 未指定時に `Edit`・`Write`・`Bash` が提供されたことには、それぞれ予備試行の記録がある。原稿でも予備実験での観察と明示している。[予備実験の記録](prelim-final-summary.md)

## 公式資料との照合と未確認事項

- **筆者訳（20・59・146行）**　3件とも引用元の本文と公開日が一致する。引用は順に、環境側で先に境界を設計する原則、重要なインフラで人が慎重にレビューする必要性、サンドボックス内で操作ごとの確認を減らす効果に対応する。149行では、最後の引用を筆者のジョブ分離設計にどう当てはめたかを説明している。[How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude)、[How we built Claude Code auto mode](https://www.anthropic.com/research/claude-code-auto-mode)、[Beyond permission prompts](https://www.anthropic.com/research/claude-code-sandboxing)
- **対象版（10〜13行）**　フォーク由来のPRを既定でスキップする変更はAction v1.0.288のリリース本文に記載されている。原稿の確認日である2026-12-06（JST）時点の最新版も、Action v1.0.296、Claude Code 2.1.337で公開記録と一致する。動作を実測したのはAction v1.0.286とClaude Code 2.1.330の組み合わせで、新しい版の挙動は未検証と明記している。[v1.0.288のリリース記録](https://api.github.com/repos/anthropics/claude-code-action/releases/tags/v1.0.288)、[Action v1.0.296](https://api.github.com/repos/anthropics/claude-code-action/releases/tags/v1.0.296)、[Claude Code v2.1.337](https://api.github.com/repos/anthropics/claude-code/releases/tags/v2.1.337)
- **CLIと権限モード（53〜55・187行）**　`--allowedTools`、`--tools`、`dontAsk` の説明は確認日時点の公式資料に対応する。これらの資料は更新されるため、187行にはClaude Code 2.1.330当時の記述とは未照合であることを明記している。[CLI reference](https://code.claude.com/docs/en/cli-reference)、[Permissions](https://code.claude.com/docs/en/permissions)