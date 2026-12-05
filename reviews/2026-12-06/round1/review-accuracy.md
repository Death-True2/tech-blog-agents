# 技術的な正確さのレビュー

| 項目 | 結果 |
|---|---|
| 対象ファイル | [drafts/claude-code-action-least-privilege-review.md](drafts/claude-code-action-least-privilege-review.md) |
| 担当観点 | 技術的な正確さ |
| 判定 | **`needs_fix`**（要修正3件） |
| 公式資料の確認日 | 2026-12-06 |
| 引き継ぎ指摘 | なし |

## 要修正

1. **`accuracy-01`　GitHubへの投稿権限とランナー上のファイル変更を区別する（図2の91行、本文150・177行）。** 実測ワークフローで確認できたのは、レビュージョブの `GITHUB_TOKEN` を `contents: read` と `pull-requests: read` に絞り、PRへの投稿権限を別ジョブに置いたことです。実験Bでは両構成とも `--tools` を省略し、同条件の予備試行では `Edit`、`Write`、`Bash` もツール一覧に含まれていました。ローカルの全書き込み経路を拒否できるかは未確認です。図2には「基本構成で事前許可したツール」と明記し、本文は「基本構成では `Read`・`Glob`・`Grep` を事前許可し、PRへの投稿権限は投稿ジョブだけに与えました」としてください。[予備試行のツール一覧](prelim-final-summary.md:55)

2. **`accuracy-02`　auto modeで分類器が判断する範囲を限定する（58行）。** 「許可ルールにない呼び出しは分類器が判断します」には、ワークスペース内の読み取りやファイル編集まで含まれます。Action v1.0.286の公式資料では、これらは確認なしで進むと説明しています。「Actionは通常auto modeを使います。ワークスペース内の読み取りや編集は確認なしで進みます。事前許可されていないシェルコマンドなどは、安全性の審査を通れば実行されます」としてください。[v1.0.286のPermission mode](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#permission-mode)

3. **`accuracy-03`　未指定の権限が `none` になる条件を示す（53行）。** GitHub Actionsでは、`permissions` で個別の権限を指定すると、列挙しなかった権限が `none` になります。ワークフローとジョブの両方で `permissions` を省略した場合、権限の計算はリポジトリなどの既定設定から始まります。表を「`GITHUB_TOKEN` の権限。個別に権限を指定すると、列挙しなかった権限は `none`」に改めてください。[GitHub公式の権限計算](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#how-permissions-are-calculated-for-a-workflow-job)

## 実測結果の照合

実験Aのautoは1回の観察で、分類器がその操作を認めた内部理由は未確認です。HTTP 403も別PR・別ワークフローでの事前確認1回として記載されており、原稿は実験の範囲を正しく示しています。[本試行の結果](exp-main-results-summary.md:48)

実験Bの各セルの3/3は、事前に定めた指摘条件を満たした回数と一致します。B-CROSSでは6試行すべてで単位の不整合を指摘し、6試行すべてで既存テストについて根拠欄に誤りがありました。テスト実行追加許可の9試行では、Bashの呼び出しも拒否も0回でした。「テスト実行の効果は未測定」という結論は妥当です。[実験Bの集計と根拠欄の確認結果](exp-main-results-summary.md:67)

## 任意の指摘

**13行の `github_token` に「本実験では明示的に指定」と添えると、標準構成との違いが明確になります。** v1.0.286の入力表では独自のGitHub App向けと説明しています。同版の実装は明示されたトークンを優先し、省略時にOIDC経由でAppトークンを取得します。実験で使用した認証経路の記述は実装と整合しています。[v1.0.286の入力表](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#configuration)、[トークン取得実装](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/src/github/token.ts#L159-L175)