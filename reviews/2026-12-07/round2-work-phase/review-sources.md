<!-- 2回目のレビュー（iteration 3）の作業フェーズの出力を、TAKT のセッションログから抜き出したもの。この後のレポートフェーズは Codex の利用上限で中断したため、正式なレポートファイルは作られていない。 -->

# 出典と検証状況

**判定は `approved`。** [対象原稿](drafts/claude-code-action-least-privilege-review.md)の修正3箇所は、公式仕様または実験記録と一致する。引き継いだ要修正3件と任意1件はすべて解消しており、新規の指摘はない。レビュー確認日は2026-12-07。

## 今回の修正と根拠

| 原稿 | 確認結果 |
|---|---|
| 52行・`permissions` の継承 | GitHubは、企業・組織・リポジトリの既定設定を出発点に、ワークフロー全体、ジョブの順で権限を調整する。個別に権限を指定した場合は未列挙の権限が `none` になる。修正版は、ジョブ側だけで設定を省略する場合と、両方で省略する場合を書き分けている。[GitHub公式の権限計算手順](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#how-permissions-are-calculated-for-a-workflow-job) |
| 67行・A-ALLOW-OFF | 事前許可から外した対象を `go test` と明記した。Bashは提供された状態で、`dontAsk` のもとで `go test` の呼び出し1件が拒否されたという実測に一致する。[本試行の集計](exp-main-results-summary.md:49) |
| 104行・ラベル付与前の照合 | ラベル付与前にはワークフローの外でPRのhead SHAと変更ファイル一覧を固定値と照合し、起動後はcheckout前にPR番号とhead・baseのSHAを `EXP_ALLOWLIST` と照合する。照合対象は固定ワークフロー44〜47行、付与直前の再確認は実験記録17行に対応する。[固定ワークフロー](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L44-L50)、[実験記録](exp-stage3-notes.md:17) |

## 引き継いだ指摘

| 識別子 | 状況 | 現行原稿の根拠 |
|---|---|---|
| `sources-01` | 解消 | 52行で、個別指定時の `none` と、各階層で設定を省略した場合の継承を区別した。 |
| `sources-02` | 解消 | 57・188行は実測版のコミットを参照する。ワークスペース内の読み取り・ファイル編集は確認なしで進み、それ以外で許可ルールが扱わない呼び出しが安全性レビューの対象になると説明している。[v1.0.286の usage.md](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#permission-mode)、[同版の security.md](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/security.md#auto-mode-is-a-review-not-a-boundary) |
| `sources-03` | 解消 | 11行に、ジョブの権限を検証するため `github_token` を明示した理由と、公式入力表の案内を併記した。119行の `${{ github.token }}` は実装と一致する。[固定版の入力表](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#inputs)、[実測ワークフロー149行](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L149) |
| `sources-04` | 解消（任意） | 104・189行から実測ワークフローの固定コミットを参照できる。図2の構造化出力を成功結果から抽出する処理も確認できる。[実測ワークフロー177〜198行](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L177-L198) |

## 実測の範囲と未確認事項

実験Aのauto modeは `go build` が実行された1回の観察で、許可の内部理由は未確認と明記されている。HTTP 403も別PR・別ワークフローでの事前確認1回として扱っている。実験BのPASSは事前の指摘条件を満たした回数であり、B-CROSSでは6回とも条件を満たし、6回とも既存テストについて根拠欄に誤りがあった。追加許可の9試行ではBashの呼び出し・拒否がともに0回で、テスト実行の効果は未測定としている。[承認済みの実験集計](exp-main-results-summary.md)

原稿187行は、CLIと権限モードの説明に、記事の資料確認日である2026-12-06時点の公式資料を用いたと明記している。Claude Code 2.1.330当時の資料との一致と、新しい版での動作は未確認である。[CLI reference](https://code.claude.com/docs/en/cli-reference)、[Permissions](https://code.claude.com/docs/en/permissions)
