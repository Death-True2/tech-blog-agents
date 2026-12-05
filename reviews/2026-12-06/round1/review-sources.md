# 出典と検証状況のレビュー

| 項目 | 結果 |
|---|---|
| 対象ファイル | [drafts/claude-code-action-least-privilege-review.md](drafts/claude-code-action-least-privilege-review.md) |
| 担当観点 | 出典と検証状況 |
| 判定 | `needs_fix`（要修正3件、任意1件） |
| 外部資料の確認日 | 2026-12-06 |
| 引き継ぎ指摘 | なし |

実験A・Bの数値と結論は承認済みの集計に沿っている。修正が必要なのは、`permissions` の省略時の扱い、auto modeで安全性レビューに回る呼び出しの範囲、実験で `github_token` を明示した理由の3点である。

## 要修正

| 識別子 | 該当箇所 | 問題・根拠・修正案 |
|---|---|---|
| `sources-01` | 53行、`permissions` の説明 | 「指定しない権限は `none`」では、`permissions` 自体を省略した場合にも当てはまると読める。GitHub Docsによれば、個別の権限を指定すると、列挙しなかった権限が `none` になる。`permissions` 自体を省略した場合は既定設定が適用される。表には「個別の権限を指定すると、列挙しなかった権限は `none`」と記す。[GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions) |
| `sources-02` | 58・189行、auto modeの説明と出典 | 「許可ルールにない呼び出しは分類器が判断」では、安全性レビューの対象を広く説明しすぎている。実測版の `usage.md` に沿って「ワークスペース内の読み取りとファイル編集は確認なしで実行する。それ以外の呼び出しで許可ルールが扱わないものは安全性レビューに回る」と記す。58・189行のAction資料を実測版の固定リンクに変更し、189行の版に関する注記も更新する。[v1.0.286の usage.md](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#permission-mode)、[同版の security.md](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/security.md#auto-mode-is-a-review-not-a-boundary) |
| `sources-03` | 13・26・120行、`github_token` の指定 | 実測版の `usage.md` の入力表は、独自のGitHub Appを接続する場合にこの入力を指定するよう案内している。同版の `security.md` には、`allowed_non_write_users` を使う場合にジョブの `GITHUB_TOKEN` を渡すという別条件の案内がある。実測ワークフロー149行では `${{ github.token }}` を明示している。設定例のそばに「本実験では、ジョブの `permissions` の効果を確かめるため、`github_token` に `${{ github.token }}` を明示した」と補い、入力表を参照できるようにする。[固定版の入力表](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md)、[固定版のセキュリティ文書](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/security.md) |

## 実測・引用の照合結果

- **実験A**　7試行の記述は承認済み集計と一致する。A-MODE-AUTOは1回の観察で、実行を認めた内部理由は未確認。HTTP 403も別PR・別ワークフローでの事前確認1回として記述されている。[本試行の集計](exp-main-results-summary.md)
- **実験B**　18試行のPASSは、事前に定めた指摘条件を満たした回数である。追加許可の9試行ではBashの呼び出し・拒否がともに0回で、テスト実行の効果は未測定。B-CROSSでは6試行すべてで指摘が条件を満たし、根拠欄には既存テストについての誤りがあった。これらの記述は集計と一致し、構成の優劣・同等性・検出率に結論を広げていない。[本試行の集計](exp-main-results-summary.md)
- **予備実験**　143行の「テストのプロセスからGITHUB_TOKENが環境変数として見えた」という観察は、予備実験の記録に対応する。[予備実験の記録](prelim-final-summary.md:97)
- **引用**　21・60・147行の筆者訳には、それぞれ対応する原文があり、公開日も一致した。147行の原文が扱うのはサンドボックスの境界であり、原稿はその直後に筆者の構成への適用を説明している。[How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude)、[How we built Claude Code auto mode](https://www.anthropic.com/research/claude-code-auto-mode)、[Beyond permission prompts](https://www.anthropic.com/research/claude-code-sandboxing)
- **版の確認範囲**　Actionの `usage.md` と `security.md` は実測版v1.0.286の固定コミットで照合した。Claude CodeのCLI・権限モードは確認日現在の公式資料を参照しており、2.1.330時点の記述とは未照合。188行の注記は妥当である。Action v1.0.295の公開ページは確認できたが、新しい版での動作は未確認である。[CLI reference](https://code.claude.com/docs/en/cli-reference)、[Permissions](https://code.claude.com/docs/en/permissions)、[v1.0.295リリース](https://github.com/anthropics/claude-code-action/releases/tag/v1.0.295)

## 任意の指摘

`sources-04` — 105行の「実測のワークフロー」に固定コミットへのリンクを付けると、読者が設定例と実装を照合できる。図2の `structured_output` は、実装の177〜198行で `steps.claude.outputs.execution_file` 内の成功結果から抽出している。[実測ワークフローの抽出処理](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L177-L198)