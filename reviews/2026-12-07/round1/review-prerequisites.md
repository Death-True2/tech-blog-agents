## 実行前の条件

**判定　`needs_fix`（新規の要修正1件、任意0件。前回の2件は解消）**  
**対象ファイル**　[drafts/claude-code-action-least-privilege-review.md](drafts/claude-code-action-least-privilege-review.md)  
**確認日**　2026-12-07

### prerequisites-03（要修正）ラベルを付ける前の照合を明記する

第3節104行には、ラベル付与でレビュージョブが起動し、checkout前にPR番号・head SHA・base SHAを `EXP_ALLOWLIST` と照合する手順があります。ここで抜けているのは、**ラベルを付ける前に、ワークフローの外で何を確認したか**です。`pull_request` ではPRの変更がワークフロー定義にも反映されるため、ジョブ内の照合が機能するには、その照合手順自体が保たれている必要があります。実測ワークフローの44〜50行にこの前提と外部での確認項目が記され、実験ノート17行にもラベル付与直前の再確認が記録されています。[実測ワークフロー（固定コミット）](https://github.com/tech-organization-mame/test-actions-go/blob/190e51fcaf6bd0ef395a418f1de1a69ce3c31097/.github/workflows/review-exp.yml#L44-L50)・[実験ノート](exp-stage3-notes.md:17)

104行の「checkout前に」の直前に、次の一文を加えてください。

> PRの変更はワークフロー定義にも反映されるため、実験ではラベルを付ける前に、ワークフローの外でPRのhead SHAと変更ファイル一覧を事前に固定した値と照合しました。

### 引き継いだ指摘

| 識別子 | 判定 | 確認結果 |
|---|---|---|
| prerequisites-01（要修正） | 解消 | 原稿12・104行に、同一リポジトリの実験用PRが対象であること、起動に使うラベル、checkout前に `EXP_ALLOWLIST` と照合するPR番号・head SHA・base SHAが明記されています。 |
| prerequisites-02（任意） | 解消 | 原稿12行の `ubuntu-latest` と、`actions/setup-go` が `go.mod` に従ってGoを用意する説明は、実測ワークフロー28・67〜69行と一致します。 |

### その他の確認範囲

原稿10〜13行には、Actionの版と固定SHA、Claude Codeの版、モデル、OAuth認証方式が記載されています。118〜119行のOAuthシークレット名と `github_token` の入力元、112〜114行のレビュー権限（`contents: read`、`pull-requests: read`）、129〜131行の投稿権限（`pull-requests: write`）は実測ワークフローと一致しました。

ワークフローの内容は2026-12-07にローカルの固定コミットで確認しました。上記URLの到達性と、Claude Code 2.1.330時点のCLI・Permissions資料との一致は未確認です。