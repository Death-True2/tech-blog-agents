# 執筆時点の最新性レビュー

**判定は `needs_fix`（要修正2件）。** 対象ファイルは `drafts/claude-code-action-least-privilege-review.md`。初稿の資料確認日とレビューでの公式資料確認日は、ともに **2026-12-06**。

| 対象 | 実測に採用した版 | 確認日の最新安定版 | 最新安定版の公開日（UTC） |
|---|---|---|---|
| Claude Code Action | v1.0.286（コミットSHAで固定） | [v1.0.295](https://github.com/anthropics/claude-code-action/releases/tag/v1.0.295) | 2026-12-04 |
| Claude Code CLI | 2.1.330 | [2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) | 2026-12-04 |

## 要修正

**freshness-01　冒頭「対象と確認日」に、実測したPRの範囲と後続版での変更を明記する。** 原稿にはActionの最新版が記されているが、CLIの最新版と、PRレビューの起動条件に関わる変更が抜けている。Action v1.0.288では、フォーク由来のPRを既定でスキップするようになった。比較条件をそろえるために版を固定し、同一リポジトリ内のPRで実測したことを明記する。その直後に、上表の最新安定版とフォークPRの扱いを添えれば、読者は自分の環境に結果を適用できるか判断できる。[v1.0.288 リリースノート](https://github.com/anthropics/claude-code-action/releases/tag/v1.0.288)

**freshness-02　第2節のauto modeと第3節の認証設定を、採用版の文書に結び付ける。** 第2節の「許可ルールにない呼び出しは分類器が判断します」は、安全性レビューの対象を広く読める。v1.0.286の説明に合わせ、「既定のauto modeでは、ワークスペース内の読み取りと編集は確認なしで進みます。それ以外のツール呼び出しのうち、許可ルールで扱われないものを安全性レビューが判断します」と修正する。本文と参考資料は同じタグの `usage.md` と `security.md` にリンクする。また、同版の `usage.md` は `github_token` 入力を独自のGitHub App接続時向けと案内している。第3節の `${{ github.token }}` は、筆者がv1.0.286で実測した指定であると設定例に添える。[v1.0.286 Usage](https://github.com/anthropics/claude-code-action/blob/v1.0.286/docs/usage.md)・[v1.0.286 Security](https://github.com/anthropics/claude-code-action/blob/v1.0.286/docs/security.md)

現行のCLI文書と2.1.330当時の記述との厳密な対応、および採用した旧版の保守期限は未確認。任意の指摘、前回からの引き継ぎ指摘はともにない。