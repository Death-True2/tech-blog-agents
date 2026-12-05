# 8観点レビューの結果と原稿の修正（2026-12-06）

対象：`drafts/claude-code-action-least-privilege-review.md`
ワークフロー：TAKT `tech-blog-review`（review-article：Codex による8観点の並列レビュー → revise-article：Claude による修正、最大5ステップ）
実行：2026-12-06 08:23:06〜08:27:46 JST（run `20261205-232306-drafts-claude-code-action-leas`）

## 結論：ワークフローは途中で失敗した（2回目のレビューが利用上限で中断）

| 反復 | ステップ | 結果 |
|---|---|---|
| 1 | review-article（1回目のレビュー） | 8観点すべて完了。approved 2、needs_fix 6 |
| 2 | revise-article（TAKT による修正） | 完了。要修正11件すべてに対応 |
| 3 | review-article（2回目のレビュー） | **失敗**。Codex の利用上限（`rate_limited`、「retry after 1:23 PM」）。7観点は結果なし。再現性の観点だけ作業フェーズが完了し、レポートの段階で上限に達した |

TAKT は `Workflow failed after 3 iterations ... hit a rate limit and no fallback provider is configured`（終了コード3）で停止した。**修正後の原稿は、2回目のレビューでは再現性の観点しか確認されていない。** 残り7観点の再レビューは未実施。

- 予定は 08:15 JST の開始だったが、実際の開始は 08:23:05 JST だった（待機スクリプトのログの1行目）。理由は確認していない。
- 失敗後に、自動での再実行はしていない。

## 観点ごとの判定

| 観点 | 1回目 | 2回目（修正後） |
|---|---|---|
| 技術的な正確さ（accuracy） | needs_fix（要修正3） | 未実施（利用上限） |
| 出典と検証状況（sources） | needs_fix（要修正3、任意1） | 未実施（利用上限） |
| 実行前の条件（prerequisites） | needs_fix（要修正1、任意1） | 未実施（利用上限） |
| 手順とコードの再現性（reproducibility） | needs_fix（要修正2） | **approved**（01・02 とも解消。作業フェーズの出力だけ） |
| 構成と読者への適合（audience） | needs_fix（要修正1） | 未実施（利用上限） |
| 公開可否（publishability） | approved（任意1） | 未実施（利用上限） |
| 執筆時点の最新性（freshness） | needs_fix（要修正2） | 未実施（利用上限） |
| サイトとの整合性（site-fit） | approved（任意1） | 未実施（利用上限） |

- `round1/`：1回目のレポート8件。TAKT の run の `reports/` からの写し。
- `round2-partial/review-reproducibility.md`：2回目の再現性の観点の作業フェーズの出力。TAKT のセッションログから抜き出した。正式なレポートファイルではない。この出力の行番号（106・162行）は、下記「筆者の追加修正」でHTMLコメントを消す前のもの（現在は2行ずれる）。
- 公開用に、写しの中のローカルの絶対パスを相対パスに置き換えた。それ以外は変更していない。原本はローカルの `.takt/runs/` にある（リポジトリには含めない）。

## 原稿の修正

### TAKT の修正（revise-article）：1回目の要修正への対応

| 指摘 | 修正 |
|---|---|
| accuracy-01、audience-01 | 次の3箇所で、「書き込みと投稿を設定で外した」「読み取りだけを与えた」という言い過ぎを直した。<br>・図2の Claude の箱：「Read・Glob・Grep を事前許可（基本構成）」<br>・第3節の末尾：トークンは読み取り専用、投稿権限は投稿ジョブだけ。`--tools` は未指定で、ランナー上のファイル変更までは封じていないと明記<br>・まとめ：同じ趣旨に修正 |
| accuracy-02、sources-02、freshness-02 | auto mode の説明を v1.0.286 の `usage.md` に合わせた。読み取りと編集は確認なしで進み、許可ルールが扱わない呼び出しは安全性レビューが判断する。Action の資料へのリンクは、実測版の固定コミットにした |
| accuracy-03、sources-01 | `permissions` の説明を直した。個別に権限を指定すると、列挙しなかった権限は `none` になる。省略時は既定設定になる |
| sources-03 | `github_token` を明示した理由と、入力表の説明（独自の GitHub App 向け）を冒頭に書いた |
| freshness-01 | 冒頭に次を加えた。<br>・比較のため版を固定したこと<br>・確認時点の最新版<br>・v1.0.288 以降、フォーク由来の PR を既定でスキップすること<br>・対象は同一リポジトリの実験用 PR だけであること |
| prerequisites-01、reproducibility-01 | YAML の前に、実測ワークフローの固定コミットへのリンクを置いた。あわせて次の3点を説明した。<br>・ラベルで起動すること<br>・`EXP_ALLOWLIST` で照合すること<br>・`VALID`／`POST_OK`／HTTP 200 の意味 |
| reproducibility-02 | 実験Bの表に「PASS条件」の列と PR 番号を加えた |
| 任意 | 次の3つを取り込んだ。<br>・site-fit-01：タグを `Claude Code` にした<br>・prerequisites-02：ランナーと Go の準備<br>・sources-04：ワークフローへのリンク |

### 筆者（Claude Opus 5.5）の追加修正

TAKT の修正が加えた事実は、次の資料と突き合わせて確かめた。

- 実測ワークフロー（`190e51f` の `review-exp.yml`）：28・67・69・45〜50・75・94・238・322行
- v1.0.286 の固定コミットの `usage.md`（Permission Mode、入力表）と `security.md`
- v1.0.288 のリリースノート
- `prelim-final-summary.md` の PRE-06（`--tools` を指定しない場合の init のツール一覧に、Bash・Edit・Write が含まれる）

そのうえで、次を直した。

1. **最新版の表記。** 「確認時点の最新安定版は Action v1.0.295」を「最新版は Action v1.0.296（2026-12-05 UTC公開）」にした。v1.0.296 はレビューの実行中（2026-12-05T23:25:30Z）に公開されていた。Claude Code 2.1.337 は、確認時点の最新のまま。
2. **auto mode の表記。** 「Actionは通常auto modeで動きます」を「既定ではauto modeで動きます」にした。原文の by default に合わせた。
3. **HTMLコメントの削除。** 冒頭の編集メモのHTMLコメントを削除した（publishability-01、任意）。内部の資料名と承認段階が、公開リポジトリに出るのを避けるため。
4. **第3節末尾の圧縮。** 内容を変えずに短くした（字数の調整）。

実験結果や結論の範囲は変えていない。主張しないことも、引き続き主張していない（PASS の意味、テスト実行の効果は未測定、構成の優劣・同等性・検出率、A-MODE-AUTO は観察のみ、403 は別 PR での1回の観察）。

## 残っている課題

- **2回目のレビューが7観点で未実施。** 利用上限の解除後に `tech-blog-review` を再実行して確認する必要がある。とくに、正確さ・出典・最新性の観点で、追加した記述（v1.0.288 の変更、入力表の説明、auto mode の範囲）を確かめたい。
- **字数。** 本文（地の文）は初稿より約440字増え、初稿の数え方で約3,100字になった。目安の2,500〜3,000字を少し超える。表を含めると約3,700字。
- **未照合・未確認の事項。** Claude Code の CLI と Permissions の資料は、2.1.330 当時の記述と未照合（参考資料に注記済み）。豆蔵サイトの一部のタグページが404。Zenn・Qiita との差別化は未調査。NIST・OWASP は未確認で、本文に入れていない。新しい版での挙動と、auto mode が実行を認めた内部理由も未確認。
- **人のレビュー。** 原稿は公開前の下書き。著者による最終確認を受けていない。
