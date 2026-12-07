# 執筆時点の最新性レビュー

**判定は `approved`。** 対象原稿 `drafts/claude-code-action-least-privilege-review.md` について、前回の要修正2件はいずれも解消しました。新たな要修正・任意の指摘はありません。

## 採用版と最新安定版

初稿の公式資料確認日は **2026-12-06**、今回のレビューで以下の公式資料を確認した日は **2026-12-07** です。両日時点の最新安定版は原稿13行の記載と一致します。

| 対象 | 実測に採用した版 | 最新安定版 | 最新安定版の公開日（UTC） | 出典 |
|---|---|---|---|---|
| Claude Code Action | v1.0.286（コミット `acfe799` で固定） | v1.0.296 | 2026-12-05 | [公式リリース一覧](https://github.com/anthropics/claude-code-action/releases) |
| Claude Code CLI | 2.1.330 | 2.1.337 | 2026-12-04 | [公式リリース一覧](https://github.com/anthropics/claude-code/releases) |

## 引き継いだ指摘

- **freshness-01　解消。** 原稿10〜13行には、比較条件をそろえるために版を固定したこと、実測対象は同一リポジトリ内のPRに限ること、新しい版での挙動は未検証であることが明記されています。フォーク由来のPRを既定でスキップする変更はv1.0.288で導入され、v1.0.296でも `allow_fork_prs` の既定値は `false` です。[v1.0.288リリースノート](https://github.com/anthropics/claude-code-action/releases/tag/v1.0.288)・[v1.0.296入力表](https://github.com/anthropics/claude-code-action/blob/v1.0.296/docs/usage.md)
- **freshness-02　解消。** 原稿57行は、採用版の既定のauto modeではワークスペース内の読み取りとファイル編集が確認なしで進み、それ以外の呼び出しのうち許可ルールが扱わないものを安全性レビューが判断する、と説明しています。11行には、公式入力表が `github_token` を独自のGitHub App向けとしていることと、実験でジョブの権限を確かめるために `${{ github.token }}` を明示した理由が記されています。設定例の119行にも実験での指定と注記されています。[採用版のUsage](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md)・[採用版のSecurity](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/security.md)

## 非推奨事項と確認範囲

原稿123〜127行の設定例は、非推奨のAction入力 `allowed_tools`・`model`・`max_turns` の移行先として公式文書が案内する `--allowedTools`・`--model`・`--max-turns` を、いずれも `claude_args` 内で使っています。[採用版の非推奨入力と移行先](https://github.com/anthropics/claude-code-action/blob/acfe7992852970efb4fee683d63d628e3e52df67/docs/usage.md#deprecated-inputs)

採用したActionとCLIの保守期限は、確認した公式リリース情報・文書からは特定できませんでした。現行のCLI・Permissions文書とCLI 2.1.330当時の記述との差分も未確認であり、原稿187行にその旨が記されています。