# 7観点の再レビューの結果と原稿の修正（2026-12-07）

対象：`drafts/claude-code-action-least-privilege-review.md`（2026-12-06 の修正版。commit c84fa0c）
ワークフロー：TAKT `tech-blog-review7`（`tech-blog-review` から再現性の観点を除き、最大3ステップにしたもの）。各観点の定義と修正のステップは、元のワークフローと一字一句同じ
実行：2026-12-07 23:25:52〜23:29:51 JST（run `20261207-142553-drafts-claude-code-action-leas`）

## 経緯

2026-12-06 の2回目のレビューは、Codex の利用上限で中断した（`reviews/2026-12-06/STATUS.md`）。完了していたのは再現性の観点だけ（approved）だったので、残りの7観点でレビューし直した。

## 結論：7観点すべての作業フェーズで approved。ただし、正式なレポートは利用上限で作られていない

| 反復 | ステップ | 結果 |
|---|---|---|
| 1 | review-article（1回目） | 7観点が完了。approved 5、needs_fix 2（要修正2件、任意1件） |
| 2 | revise-article（TAKT による修正） | 完了。3件すべてに対応 |
| 3 | review-article（2回目） | 7観点すべてが、作業フェーズ（レビュー本体）で **approved** を出した。その後のレポートフェーズで Codex の利用上限（`rate_limited`）に達し、TAKT は終了コード3で停止した |

- 2回目の判定は、TAKT のセッションログに残った作業フェーズの出力から読み取ったもの。TAKT の正式なレポートと判定の処理は経ていない。
- 失敗の後、自動での再実行はしていない。

## 観点ごとの判定

| 観点 | 1回目 | 2回目（作業フェーズ） |
|---|---|---|
| 技術的な正確さ（accuracy） | needs_fix（accuracy-03 の一部が未解消。任意1件） | approved |
| 出典と検証状況（sources） | approved（前回の4件はすべて解消） | approved |
| 実行前の条件（prerequisites） | needs_fix（新規の prerequisites-03） | approved |
| 構成と読者への適合（audience） | approved（audience-01 は解消） | approved |
| 公開可否（publishability） | approved | approved |
| 執筆時点の最新性（freshness） | approved（前回の2件は解消） | approved |
| サイトとの整合性（site-fit） | approved | approved |
| 手順とコードの再現性（reproducibility） | 今回は対象外（2026-12-06 の2回目で approved） | ― |

- `round1/`：1回目のレポート7件。TAKT の run の `reports/` からの写し。
- `round2-work-phase/`：2回目の作業フェーズの出力7件。セッションログから抜き出したもの。
- 公開用に、写しの中のローカルの絶対パスを相対パスに置き換えた。それ以外は変更していない。

## 原稿の修正（TAKT の revise-article）

| 指摘 | 修正 |
|---|---|
| accuracy-03（要修正） | `permissions` の省略時の説明を、どの階層で省略したかで分けた。ジョブ側で省略すると、ワークフロー全体の設定を引き継ぐ。両方で省略すると、リポジトリなどの既定設定が出発点になる |
| prerequisites-03（要修正） | 第3節に1文を加えた。PR の変更はワークフロー定義にも反映されるため、ラベルを付ける前に、ワークフローの外で head SHA と変更ファイルの一覧を固定値と照合した、という内容 |
| accuracy-04（任意） | 実験Aの表の A-ALLOW-OFF の条件を「`go test` の事前許可なし」にした |

追加された記述の根拠は、筆者（Claude Opus 5.5）が確かめた。prerequisites-03 の根拠は、実測ワークフロー（`190e51f`）の44〜47行のコメント（起動前の関門が head の SHA と変更ファイルの一覧を照合する）と、実験記録にある。筆者による追加の修正はない。

## 残っている課題

- **正式なレポート。** 2回目の判定は、作業フェーズの出力にとどまる。正式なレポートが必要なら、利用上限の解除後に再実行する。
- **字数。** 地の文は、初稿の数え方で約3,200字。目安の2,500〜3,000字を超えている。
- **未照合・未確認の事項。** Claude Code の CLI と Permissions の資料は、2.1.330 当時の記述と未照合（本文に注記済み）。豆蔵サイトの一部のタグページが404。Zenn・Qiita との差別化は未調査。NIST・OWASP は本文に入れていない。新しい版での挙動と、auto mode が実行を認めた内部理由も未確認。
- **人の確認。** 原稿は公開前の下書き。著者の最終確認を受けていない。
