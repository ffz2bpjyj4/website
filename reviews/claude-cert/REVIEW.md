# Claude認定試験 対策問題集（全1,850問）独立レビュー報告

## 1. 概要・メタ情報

| 項目 | 内容 |
| --- | --- |
| 対象リポジトリ | `studio-naojun/website` |
| 開始時 `main` SHA | `1a75d122b7cbd9b48bd5e4a90cc68a9d84038317` |
| 提出先ブランチ（forkのみ） | `ffz2bpjyj4/website` / `agy/claude-cert-review` |
| 実施日 | 2026-12-27 |
| レビュー・ブラインド解答モデル | **Gemini**（作成・過去確認のClaude系とは別系統） |
| 対象問題数 | 5試験 × 5回 = **1,850問**（`ccao-f` 350 / `ccdv-f` 350 / `ccdv-p` 350 / `ccar-f` 450 / `ccar-p` 350）＋ 各 `meta.json` |
| ブラインド照合結果 | **1,849 / 1,850 一致（99.95%）**。唯一の不一致は `ccar-f` 第2回 Q70（`gold=[2]`, `pred=[3]`, `B 曖昧` → 修正済み） |
| 指摘件数（修正反映済み） | **57件**（問題 56件 ＋ `meta.json` 1件 ／ **高 15 / 中 28 / 低 14**） |
| 分類別内訳 | A 正解の誤り: 2 ／ B 曖昧: 11 ／ C 解説・事実の誤り: 22 ／ D 範囲外: 2 ／ E 他試験の混入: 10 ／ F 易しすぎ: 10 |

### 実施手順（独立ブラインド方式）

1. 全25セットから `answer`・`why`・`notes`・`tip` を除去したブラインド問題ファイルを作成し、Geminiサブエージェントが正答・解説を一切読まずに全1,850問を解答。
2. 解答完了後に正答と照合し、不一致・曖昧・公式例題酷似・試験間重複・Out-of-Scope・事実疑義を抽出。
3. 確認が薄いと指定された `ccdv-f` / `ccdv-p` / `ccar-f` / `ccar-p` の**第2・3回（計600問）**は、`q`・`options`・`answer`・`why`・`notes[]`・`tip`・ケース前提を全問逐語通読して監査。
4. 正解位置・選択肢長・最長正解率・`ccao-f`開発用語混入・文字欠け・位置参照切れを全1,850問で自動監査。
5. 疑義項目は一次公式ドキュメント（2026年12月時点の `platform.claude.com/docs`, `code.claude.com/docs`, `modelcontextprotocol.io`, `support.claude.com`, 公式Exam Guide PDF）へ照合し、修正を適用。

### 選択肢・位置バランス監査（全25セット修正前ベースライン）

- 単一選択の正解位置は全セットで均等（70問セット: 各15〜16問、90問セット: 各21〜23問）。
- 最長選択肢の正解率: `11.3%〜27.4%`（理論値25%）、正解/誤答の平均文字数比: `0.99〜1.02`、長さ手掛かりフラグ: **0件**。
- `ccao-f` 350問への開発/API/CLI/SDK用語混入: **0件**。

### CCAR-F v1.2 PDF の公式性確認

- **結論: 100% 公式の配布物であることを確認。**
- `meta.json` の `guideUrl` に含まれるバケット ID `instructor/34hhd92iyp94a0gtbr15cy5jk` は、Anthropic Partner Academy（`https://anthropic-partners.skilljar.com/`）の現行公式バケットであり、全5試験のライブ認定ページが同バケットから日英ガイドを配布している。
- `meta.json` 参照の `1796944047` PDF（382,498 B / SHA-256先頭 `61dd1d423343aa63`）とライブ Skilljar の最新 `1798161298` PDF（400,680 B / SHA-256先頭 `36f39f7089507511`）の本文差分は Section 12 Accommodations の URL 1行（`pearsonvue.com/us/en/test-takers/accommodations` → `.../accommodations/pearson_approve.anthropic.html`）のみで、出題分野・比重・タスク・Out-of-Scope・公式例題12問は完全一致。

### 最新仕様（2026年12月公式Docs）確認済み項目（誤修正の防止）

ブラインド段階で疑義が挙がった以下の仕様は、いずれも2026年12月時点の公式ドキュメントで実在・正確であることを確認済みのため維持した。

- **Messages API / Platform**: mid-conversation `role: "system"` & per-message `output_config.effort`, `ramp_limit_exceeded` (429), `max_tokens: 0` cache pre-warming（Batch/extended thinking非対応）, `cache_miss_reason`, preserved thinking prefix check（`"The block is bound to a different conversation"`）, `async_tools`（`status: "running"`）, `stop_details.category: "reasoning_extraction"`, Claude 5.x undated ID（`claude-sonnet-5-6` / `claude-opus-5-6` / `claude-haiku-5-5`）と 512-token cache 最小長, Haiku 5.5 の全5段階 effort, structured outputs が `minLength`/`maxLength` を受理しつつ強制しない仕様, `task_budget`, `input_examples`, 並列 `tool_result` を別 `user` message で返すと並列呼び出しを避ける挙動, `tool_result` + 後ろのtextによる空 `end_turn`, `citations` と `output_config.format` 併用時の400, OTel API/SDK spans, OTPM の実生成 token 計上, Managed Agents self-hosted sandboxes, Claude Platform on AWS, Workload Identity Federation, 1,000 Workspaces。
- **Claude Code / Agent SDK**: `--bare`（`--settings` 指定時も hook をスキップ）, `onFailure: "block"`, `managedSourcesBehavior: "merge"`, `disableSideloadFlags`, `allowedMcpServers` + `allowManagedMcpServersOnly: true`, `claudeMdExcludes`, `REVIEW.md`（既定/base branch側を参照）, `AGENTS.md` 自動フォールバック, `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`（既定3）, `settingSources` 既定値 `["user","project","local"]`, `--permission-prompts none` / `permissions.denyInsteadOfPrompting`, `disable-model-invocation` / `user-invocable`, `dontAsk`/`acceptEdits`/`bypassPermissions`, `worktree.baseRef`, `AgentDefinition.skills`, `SessionStore`, plugin `dependencies`, `.claude/rules/` symlink, `Grep` の明示 `path` 指定時の `.gitignore` 探索, hook matcher の `mcp__<server>__.*` 正規表現, `readOnlyHint` によるカスタム tool 並列実行, `.mcp.json` 未設定 `${VAR}` の警告付き未展開読込。
- **MCP / claude.ai**: MCP 2026-07-28 の `tools/list` における `ttlMs` / `cacheScope`, claude.ai の Project 単位 `Use account memory` トグルおよびチャット単位 `Memory` トグル。

## 2. 試験 × 回の判定表（全25セット）

| 試験 | 回 | 確認数 | 指摘数（高 / 中 / 低） | 修正前判定 | 修正後 |
| --- | ---: | ---: | --- | :---: | :---: |
| `ccao-f` | 第1回 | 70 | 1（1 / 0 / 0） | 要修正 | 修正済み |
| `ccao-f` | 第2回 | 70 | 1（0 / 1 / 0） | 要修正 | 修正済み |
| `ccao-f` | 第3回 | 70 | 1（0 / 0 / 1） | 要修正 | 修正済み |
| `ccao-f` | 第4回 | 70 | 0（0 / 0 / 0） | 合格 | 合格 |
| `ccao-f` | 第5回 | 70 | 0（0 / 0 / 0） | 合格 | 合格 |
| `ccdv-f` | 第1回 | 70 | 3（3 / 0 / 0） | 要修正 | 修正済み |
| `ccdv-f` | 第2回 | 70 | 0（0 / 0 / 0） | 合格 | 合格 |
| `ccdv-f` | 第3回 | 70 | 1（0 / 0 / 1） | 要修正 | 修正済み |
| `ccdv-f` | 第4回 | 70 | 0（0 / 0 / 0） | 合格 | 合格 |
| `ccdv-f` | 第5回 | 70 | 0（0 / 0 / 0） | 合格 | 合格 |
| `ccdv-p` | 第1回 | 70 | 1（0 / 1 / 0） | 要修正 | 修正済み |
| `ccdv-p` | 第2回 | 70 | 5（3 / 1 / 1） | 要修正 | 修正済み |
| `ccdv-p` | 第3回 | 70 | 5（0 / 3 / 2） | 要修正 | 修正済み |
| `ccdv-p` | 第4回 | 70 | 2（0 / 2 / 0） | 要修正 | 修正済み |
| `ccdv-p` | 第5回 | 70 | 0（0 / 0 / 0） | 合格 | 合格 |
| `ccar-f` | 第1回 | 90 | 1（0 / 0 / 1） | 要修正 | 修正済み |
| `ccar-f` | 第2回 | 90 | 8（1 / 7 / 0） | 要修正 | 修正済み |
| `ccar-f` | 第3回 | 90 | 7（2 / 3 / 2） | 要修正 | 修正済み |
| `ccar-f` | 第4回 | 90 | 1（0 / 1 / 0） | 要修正 | 修正済み |
| `ccar-f` | 第5回 | 90 | 2（0 / 1 / 1） | 要修正 | 修正済み |
| `ccar-p` | 第1回 | 70 | 4（3 / 1 / 0） | 要修正 | 修正済み |
| `ccar-p` | 第2回 | 70 | 7（2 / 1 / 4） | 要修正 | 修正済み |
| `ccar-p` | 第3回 | 70 | 5（0 / 4 / 1） | 要修正 | 修正済み |
| `ccar-p` | 第4回 | 70 | 1（0 / 1 / 0） | 要修正 | 修正済み |
| `ccar-p` | 第5回 | 70 | 0（0 / 0 / 0） | 合格 | 合格 |

> 注: 上記25セットの指摘合計56件に加え、`ccao-f/meta.json` のメタデータ不整合 1件（`F-01`, 分類 D, 重大度 中）を含め、**総計 57件（高 15 / 中 28 / 低 14）**。

## 3. 指摘一覧（全57件・`findings.json` と1対1一致）

| ID | 試験 | 回 | 問 | 分類 | 重大度 | 根拠URL | 内容・直し案（すべて反映済み） |
| --- | --- | ---: | ---: | --- | :---: | --- | --- |
| F-01 | `ccao-f` | `meta.json` | — | D 範囲外 | 中 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946609/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf | **指摘:** meta.jsonのdomains[].skillsが全分野で空配列、D3.count=11/D4.count=12が全5回の実データ（D3=10, D4=13）と不一致。<br>**修正:** meta.jsonのD3.countを10・D4.countを13へ揃え、実データおよびCCAO-F v1.1公式ガイドの21スキルを各分野のskillsへ登録（問題セット側の分野配分は不変）。 |
| F-02 | `ccao-f` | 第1回 | Q5 | F 易しすぎ | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946609/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 公式Exam Guide Sample 3（氏名・メール列と自由記述PIIを含むCSVのコード実行分析、incognito/制限Projectの誤答構成）と酷似。<br>**修正:** Slack connectorの参照チャンネル選定と顧客固有情報の手元匿名化を問う別シナリオへ全面書き換え（answer位置[1]・D6/Case 1維持）。 |
| F-03 | `ccao-f` | 第2回 | Q65 | B 曖昧 | 中 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946609/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 1場面25分の台本を2場面15分に収める要件に対し、正解選択肢[1]が「手順に沿った部分はそのまま残し」と字義上矛盾していた。<br>**修正:** options[1]を「手順に沿った表現を活かしつつ、場面を2つに整理して15分に収める」へ修正し、why・notes[1]も整合。 |
| F-04 | `ccao-f` | 第3回 | Q57 | B 曖昧 | 低 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946609/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 「元の資料」が医療職確認済みかどうか不明瞭で、元の資料どおりに直す選択肢[3]と解釈が割れ得た。<br>**修正:** 問題文で元の資料を「医療職未確認の事務メモ」と明記し、notes[3]で医療職確認済み正式文書の転記時との違いを補足。 |
| F-05 | `ccdv-f` | 第1回 | Q2 | F 易しすぎ | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 公式Exam Guide Sample 1（streaming応答の途中切れ、stop_reason未読、max_tokens倍増・一括取得等の誤答構成）と酷似。<br>**修正:** 429/529と400が混在する状況での選択的リトライ・retry-after・jitter付きbackoff設計へ全面書き換え（answer位置[1]維持）。 |
| F-06 | `ccdv-f` | 第1回 | Q3 | F 易しすぎ | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 公式Exam Guide Sample 3（1文説明の返金/注文toolに自然文が渡る不具合と誤答構成）と酷似。<br>**修正:** 過大な生JSON応答（内部log/base64含む18,000 tokens）に対する検索引数追加と応答整形を問う別問題へ全面書き換え（answer位置[0]維持）。 |
| F-07 | `ccdv-f` | 第1回 | Q8 | F 易しすぎ | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 公式Exam Guide Sample 2（毎回変わる本文の後ろに単一cache breakpointを置いてcache_read=0となる構成と誤答）と酷似。<br>**修正:** 夜間一括処理へのMessage Batches API適用と評価済み定型契約への中位model適用を問う別問題へ全面書き換え（answer位置[3]維持）。 |
| F-08 | `ccdv-f` | 第3回 | Q1 | C 解説・事実の誤り | 低 | https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages | **指摘:** 会話途中のrole:'system' message自体は公式実在だが、配置制約（userターン直後に置きmessages末尾かassistant直前）の補足がなかった。<br>**修正:** whyとtipに本文を持つ途中system messageの配置制約を追記。 |
| F-09 | `ccdv-p` | 第1回 | Q41 | E 他試験の混入 | 中 | https://platform.claude.com/docs/en/build-with-claude/compaction | **指摘:** ccdv-f第3回Q1と「途中方針変更で先頭system promptを書き換えcache崩れ→末尾system message追加」という題意・解法が酷似。<br>**修正:** 長時間調査の自動要約で除外条件や調査済みIDが抜け落ちる問題に対する構造化外部memory永続化へ全面書き換え（answer位置[3]維持）。 |
| F-10 | `ccdv-p` | 第2回 | Q8 | C 解説・事実の誤り | 中 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf | **指摘:** 荷物tool(2秒)は規制tool(14秒)と並列実行のためクリティカルパスは14+9+13=36秒だが、問題文・解説が38秒と二重計上していた。<br>**修正:** 問題文とwhyを「平均36秒」「規制14秒（並列の荷物2秒を隠している）」へ修正。 |
| F-11 | `ccdv-p` | 第2回 | Q41 | C 解説・事実の誤り | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf | **指摘:** options[3]の末尾が「少なくす」と1文字欠落していた。<br>**修正:** options[3]末尾を「少なくする」へ修正。 |
| F-12 | `ccdv-p` | 第2回 | Q58 | C 解説・事実の誤り | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf | **指摘:** options[3]の末尾が「少なくす」と1文字欠落していた。<br>**修正:** options[3]末尾を「少なくする」へ修正。 |
| F-13 | `ccdv-p` | 第2回 | Q60 | C 解説・事実の誤り | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf | **指摘:** 正解選択肢options[0]の末尾が「全体を戻せる」と不自然な途中で切れていた。<br>**修正:** options[0]末尾を「全体を戻せるようにする」へ修正。 |
| F-14 | `ccdv-p` | 第2回 | Q65 | B 曖昧 | 低 | https://code.claude.com/docs/en/managed-settings | **指摘:** 2つ選択の正解が補完関係ではなく相互排他な代替案（merge設定 vs 単一配布元統合）だが、設問文が単独有効の選択を明示していなかった。<br>**修正:** 設問末尾を「それぞれ単独で問題を解決できる対応を2つ選んでください。（2つ選択）」へ明確化。 |
| F-15 | `ccdv-p` | 第3回 | Q3 | C 解説・事実の誤り | 中 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf | **指摘:** 旧版94%(282/300)から安全2問減・他8問増なら288/300=96%となり、問題文の「新版95%(285/300)」と計算が矛盾。<br>**修正:** 「8問多く正解しています」を「5問多く正解しています」（282-2+5=285/300=95%）へ修正。 |
| F-16 | `ccdv-p` | 第3回 | Q29 | C 解説・事実の誤り | 中 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf | **指摘:** 「2.5mgが25mgになった」のに「要約の文章で『2.5』が抜けていました」と表現が不整合だった。<br>**修正:** 「要約の文章で『2.5mg』の小数点が抜け、『25mg』になっていました。」へ修正。 |
| F-17 | `ccdv-p` | 第3回 | Q32 | B 曖昧 | 低 | https://platform.claude.com/docs/en/build-with-claude/prompt-caching | **指摘:** 2つ選択の正解が相互排他な代替案（小口統合 vs 共通workspace復帰）だが、設問文が単独有効の選択を明示していなかった。<br>**修正:** 設問末尾を「それぞれ単独で有効なものを2つ選んでください。（2つ選択）」へ明確化。 |
| F-18 | `ccdv-p` | 第3回 | Q39 | C 解説・事実の誤り | 低 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf | **指摘:** Case 08の調査全体2〜4時間に対し、60回の並列検索待ち約90秒を「目標を超える原因の大半」としており規模感が合わなかった。<br>**修正:** 「調査の前段となる公報の一括収集は目標5分ですが、目標を超える原因の大半は、この検索の待ちです。」へ補足修正。 |
| F-19 | `ccdv-p` | 第3回 | Q65 | C 解説・事実の誤り | 中 | https://platform.claude.com/docs/en/build-with-claude/prompt-caching | **指摘:** notes[1]がinput_tokensについて「変化は表れますが」と記述し、cache_controlより前の変化はcache_creation_input_tokensへ移りinput_tokensは変わらないAPI仕様・後半記述と矛盾していた。<br>**修正:** notes[1]を「cache_controlより前の部分はcache_creation_input_tokensに移るだけでinput_tokensは変わらず、変化を見落とします」へ修正。 |
| F-20 | `ccdv-p` | 第4回 | Q30 | B 曖昧 | 中 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf | **指摘:** 2段cascade（5%削減・+0.8秒）を廃止する[0]を明確に優位とする遅延SLOや保守負荷の制約が問題文に書かれていなかった。<br>**修正:** 問題文に「0.8秒が遅延SLOの上限に迫り、毎月増える新手口に対する2モデル再調整の保守負担も重い」条件を追加。 |
| F-21 | `ccdv-p` | 第4回 | Q49 | B 曖昧 | 中 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf | **指摘:** 8,000献立の事前計算[0]を排除する「世帯ごとに動的に変わる」前提が問題文になく、hedged request[1]との差別化が弱かった。<br>**修正:** 問題文に人数調整・アレルギー食材差し替え・副菜組合せで毎回動的計算する旨を追記し、notes[0]も整合。 |
| F-22 | `ccar-f` | 第1回 | Q71 | C 解説・事実の誤り | 低 | https://code.claude.com/docs/en/headless | **指摘:** 正解options[3]が--json-schemaのみを挙げ--output-format json併用を省略していた（why/notes[3]は正しく併用と記載）。<br>**修正:** options[3]を「--output-format jsonと--json-schemaで指定項目を読む」へ厳密化。 |
| F-23 | `ccar-f` | 第2回 | Q6 | B 曖昧 | 中 | https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf | **指摘:** TS 5.2の「明示要求は即時引き継ぎ」と「簡単な問題は解決を提案」の境界で、1通目がやや柔らかく[0]も解釈し得た。<br>**修正:** 顧客発言を「自動対応ではなく、必ず担当の人につないでください。先月の請求が2,000円多い件を直接話したいです」へ明確化。 |
| F-24 | `ccar-f` | 第2回 | Q17 | E 他試験の混入 | 中 | https://code.claude.com/docs/en/skills | **指摘:** ccdv-f第2回Q17と「リリース系skillの自動発動防止→disable-model-invocation: true」が酷似し、CCAR-F公式ガイド列挙frontmatter外でもあった。<br>**修正:** CCAR-F TS 3.2明記の context: fork（大量出力skillのcontext隔離）を問う別シナリオへ全面書き換え（answer位置[3]維持）。 |
| F-25 | `ccar-f` | 第2回 | Q24 | B 曖昧 | 中 | https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf | **指摘:** 問いが「今回の作業の進め方」だけのため[1]（直接実行→想定外時にplan mode）も正解として成り立ち、notes[1]の反論も弱かった。<br>**修正:** 問いを「今回の作業とリーダーの『全作業plan mode』案への対応」に広げ、options[1]とnotes[1]を明確に対比修正。 |
| F-26 | `ccar-f` | 第2回 | Q31 | F 易しすぎ | 高 | https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf | **指摘:** 公式Exam Guide Sample 7（全subagent正常終了なのに3分担の偏りで他分野が欠落、分担ログ提示）と構造が酷似。<br>**修正:** 単純照会まで4 subagent固定パイプラインを通す無駄に対するcoordinatorの動的選択（TS 1.2）へ全面書き換え（answer位置[2]維持）。 |
| F-27 | `ccar-f` | 第2回 | Q46 | E 他試験の混入 | 中 | https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons | **指摘:** ccdv-f第3回Q69と「tool_resultの後ろにtextを添えると空end_turnで停止→text削除」が酷似。<br>**修正:** TS 1.1の「text block有無ではなくstop_reasonでloop終了を判定する」問題へ全面書き換え（answer位置[0]維持）。 |
| F-28 | `ccar-f` | 第2回 | Q57 | E 他試験の混入 | 中 | https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf | **指摘:** ccdv-f第4回Q40と「max_turns到達でresult空→subtype確認し上限増で同一session再開」が酷似。<br>**修正:** TS 1.1の「固定決定木によるtool順序強制 vs モデル主導agentic loop」へ全面書き換え（answer位置[1]維持）。 |
| F-29 | `ccar-f` | 第2回 | Q58 | C 解説・事実の誤り | 中 | https://code.claude.com/docs/en/managed-mcp | **指摘:** whyがclient側の許可/拒否規則について「tokenの漏れや誤用への備えにもなります」と誤述（漏洩tokenにはclient側制限は無効）。<br>**修正:** whyを「token漏洩への備えにはclient側制限だけでは足りないため、server側で閲覧専用権限に絞る対策を併用」へ修正。 |
| F-30 | `ccar-f` | 第2回 | Q70 | B 曖昧 | 中 | https://platform.claude.com/docs/en/build-with-claude/batch-processing | **指摘:** 全1,850問ブラインド照合で唯一の不一致（gold=[2], pred=[3]）。初回案生成がtoken費用の大半を占める前提がなく、分割の妥当性が判定しにくかった。<br>**修正:** 問題文に「初回案作成が全入力tokenの約75%を占めtool実行なしの1応答で完結する」前提を追記し、whyとnotes[3]も整合。 |
| F-31 | `ccar-f` | 第3回 | Q18 | C 解説・事実の誤り | 中 | https://code.claude.com/docs/en/memory | **指摘:** frontmatterのpath値がスカラー文字列になっており公式配列形式と不一致。またnotes[1]が誤答[1]（analytics/CLAUDE.md移設）を「選べる方法の1つ」と過度に容認していた。<br>**修正:** 問題文をYAMLリスト形式へ修正し、notes[1]でPython以外への読込漏れと不要frontmatter残存の問題点を明確化。 |
| F-32 | `ccar-f` | 第3回 | Q28 | D 範囲外 | 高 | https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf | **指摘:** CCAR-F v1.2公式Exam Guide Section 17 Out-of-Scope明記の「Vision/image analysis capabilities」（画面キャプチャ画像と完成図画像の比較）を主題にしていた。<br>**修正:** 範囲内のTS 3.5（請求CSV→JSON変換での具体的入出力例2〜3組とテスト駆動反復）へ全面書き換え（answer位置[0]維持）。 |
| F-33 | `ccar-f` | 第3回 | Q42 | F 易しすぎ | 高 | https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf | **指摘:** 公式Exam Guide Sample 8（検索subagent失敗時にfailure type/attempted query/partial results/alternativesを返す）と構造・4要素が酷似。<br>**修正:** TS 5.3の「アクセス失敗（timeout）と有効な0件の区別＋局所再試行＋空白注記」へ全面書き換え（answer位置[1]維持）。 |
| F-34 | `ccar-f` | 第3回 | Q49 | E 他試験の混入 | 中 | https://code.claude.com/docs/en/hooks | **指摘:** ccdv-f第4回Q12と「MCP toolのhook matcherはmcp__server__.*と指定する」が酷似。<br>**修正:** CCAR-F TS 1.5の「PostToolUse hookによる異種MCPデータ形式（Unix秒/数値コード vs ISO 8601/ラベル）の正規化」へ全面書き換え（answer位置[3]維持）。 |
| F-35 | `ccar-f` | 第3回 | Q72 | C 解説・事実の誤り | 中 | https://platform.claude.com/docs/en/build-with-claude/batch-processing | **指摘:** notes[3]/tipが「失敗番号があると結果ファイルで抜けて行がずれる」と誤述（実APIはerrored/canceled/expiredもcustom_id付きで出力）。<br>**修正:** notes[3]/tipを文字列順ソート（req-10がreq-2の前）・再投入/一部除外時の行数不一致リスクという正確な根拠へ修正。 |
| F-36 | `ccar-f` | 第3回 | Q78 | C 解説・事実の誤り | 低 | https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf | **指摘:** options[1]に活用誤り「nullを許する」があった。<br>**修正:** options[1]を「nullを許す」へ修正。 |
| F-37 | `ccar-f` | 第3回 | Q89 | C 解説・事実の誤り | 低 | https://modelcontextprotocol.io/specification/2025-11-25/server/tools | **指摘:** 問題文のMCP CallToolResult例でcontentが文字列になっており（正しくはcontentブロック配列）、プロトコル形式と不整合。<br>**修正:** contentを[{"type": "text", "text": "validation failed: see server log for request 8f2c"}]へ修正。 |
| F-38 | `ccar-f` | 第4回 | Q16 | E 他試験の混入 | 中 | https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf | **指摘:** 全30リポジトリへのmanaged settings配布を主題にしており、CCAR-F（user/project/directory階層）よりCCAR-P D7の領域に寄っていた。<br>**修正:** 単一リポジトリ内でのCLAUDE.md（指示）vs .claude/settings.json拒否規則（強制・Git共有）vs ~/.claude/settings.json（個人）へ全面書き換え（answer位置[1]維持）。 |
| F-39 | `ccar-f` | 第5回 | Q18 | E 他試験の混入 | 中 | https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+(v1.2).pdf | **指摘:** ccdv-f第1回Q66と「skill/hook/subagentをplugin化して社内marketplaceで12チーム/repoへ配布」が酷似し、CCAR-P D7範囲でもあった。<br>**修正:** CCAR-F TS 3.2の「CLAUDE.md肥大手順を.claude/skills/へ分離しallowed-tools/argument-hint設定（@importは削減不可）」へ全面書き換え（answer位置[0]維持）。 |
| F-40 | `ccar-f` | 第5回 | Q56 | B 曖昧 | 低 | https://code.claude.com/docs/en/agent-sdk/custom-tools | **指摘:** バッチ化tool[1]を除外する互換性制約が問題文になく、readOnlyHint[3]に対する選択肢差別化がやや弱かった。<br>**修正:** 問題文に「他agent・既存コード利用中のため引数や1件返却仕様は変更不可」を追記し、notes[1]も整合。 |
| F-41 | `ccar-p` | 第1回 | Q2 | F 易しすぎ | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 公式Exam Guide Sample 1（金融機関の国内所在必須 vs 新機能 vs ホスト型sessionの3すくみ、ZDR・複製誤答）と酷似。<br>**修正:** 東海証券の閉域VPCバッチ実行におけるAgent SDK自前container vs Managed Agents等の実行基盤選定へ全面書き換え（answer位置[1]維持）。 |
| F-42 | `ccar-p` | 第1回 | Q6 | F 易しすぎ | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 公式Exam Guide Sample 3（多段顧客業務の全件承認待ち→取消不可ステップ直前のみに絞り、事後監査・自信度閾値を誤答）と酷似。<br>**修正:** ミナトモールの承認形骸化（要約のみ表示・3秒承認）と承認後の引数改変を防ぐ一次データ表示＋署名紐付け設計へ全面書き換え（answer位置[3]維持）。 |
| F-43 | `ccar-p` | 第1回 | Q7 | F 易しすぎ | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 公式Exam Guide Sample 2（繁忙429＋返金後client timeout再送による二重返金、idempotency key等4選択肢1対1対応）と酷似。<br>**修正:** 529継続時の無制限再送によるworker枯渇＋未検証小型modelへの自動フォールバック事故対策へ全面書き換え（answer位置[1]維持）。 |
| F-44 | `ccar-p` | 第1回 | Q21 | E 他試験の混入 | 中 | https://code.claude.com/docs/en/headless | **指摘:** ccdv-f第1回Q20と「無人夜間jobでnpm test等のみ許可→dontAsk＋allowedTools」が酷似。<br>**修正:** 社外委託PRに対する無人 claude -p CI実行時のrepo内hook/.mcp.json自動読込み遮断（--bare/settingSources制限＋隔離）へ全面書き換え（answer位置[1]維持）。 |
| F-45 | `ccar-p` | 第2回 | Q3 | C 解説・事実の誤り | 低 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** options[4]の末尾が「開いて示せる」と他選択肢と非並列な文末になっていた。<br>**修正:** options[4]末尾を「開いて示せるようにする」へ修正。 |
| F-46 | `ccar-p` | 第2回 | Q12 | B 曖昧 | 低 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 比較案Dだけ「平均 / 95%値」と明記され、A/B/Cのlatency数値がp95であることが明記されていなかった。<br>**修正:** A/B/Cのlatency表記に「95%値」を明示（95%値420ms / 95%値780ms / 95%値1,150ms）。 |
| F-47 | `ccar-p` | 第2回 | Q23 | C 解説・事実の誤り | 低 | https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons | **指摘:** 正解options[3]の「end_turn以外の割合」はagentの中間ターンで正常に発生するtool_useまで異常扱いしてしまう。<br>**修正:** options[3]とwhyを「最終応答のstop_reason別に数え、max_tokens等の増加を知らせる」へ厳密化。 |
| F-48 | `ccar-p` | 第2回 | Q34 | C 解説・事実の誤り | 低 | https://code.claude.com/docs/en/sub-agents | **指摘:** 手元.claude/agentsではtoolsにReadとGrepのみ記載で動いていたのに、options[1]で「読み取りtool名を加え」としており不整合。<br>**修正:** 問題文に「素材管理の読み取りtool」も列挙していた旨を追記し、options[1]を「読み取りのtoolだけに保ち」へ整合。 |
| F-49 | `ccar-p` | 第2回 | Q50 | A 正解の誤り | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 正解options[0]に「漏れは98.6%と示し」と記載されており、検出率98.6%・漏れ1.4%が真逆になっていた。<br>**修正:** options[0]を「2時間は受け、検出98.6%・漏れ1.4%を示し当日中に人で補うと提案する」へ修正。 |
| F-50 | `ccar-p` | 第2回 | Q54 | C 解説・事実の誤り | 中 | https://platform.claude.com/docs/en/build-with-claude/prompt-caching | **指摘:** 誤答options[3]が「共通部分の読み取りの割合と、単価の両方を下げる」と、望ましいはずの効果の向きが逆になっていた。<br>**修正:** options[3]を「共通部分の書き込みを減らして単価も下げる」へ修正。 |
| F-51 | `ccar-p` | 第2回 | Q58 | A 正解の誤り | 高 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 1社6分では3,500社=350hに対し4並列72h=288h、滞留62 worker-hは4並列で62/4=15.5h待ちとなり24h SLA内に収まる計算誤り（破綻しない[1]が真になる）。<br>**修正:** 1社あたり9分へ変更し、月750h・月初3日525h vs 4並列288h（滞留237h≒4並列約59h待ち>24h）→8並列576hへ問題文・選択肢・why・notesを整合修正。 |
| F-52 | `ccar-p` | 第3回 | Q19 | C 解説・事実の誤り | 中 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 必要75個・在庫3箱(72個)で不足3個(1箱)に対し72箱(1,728個)発注は本来の576倍（最小発注1箱比でも72倍）だが「24倍の数」と誤記。<br>**修正:** 問題文を「洗剤を本来の必要量より数十倍も多い数で発注する案を作りました。」へ修正。 |
| F-53 | `ccar-p` | 第3回 | Q33 | C 解説・事実の誤り | 中 | https://platform.claude.com/docs/en/build-with-claude/batch-processing | **指摘:** notes[2]の「次の変更」という位置参照がpractice.jsの解説表示順（正解優先）で崩れる。また夜1時開始3時間処理が朝429と重なる設定も不自然。<br>**修正:** 開始時刻を朝6時へ変更しoptions[1]を整合、notes[2]の「次の変更」を「Batch APIへの移行」へ置換。 |
| F-54 | `ccar-p` | 第3回 | Q48 | E 他試験の混入 | 中 | https://platform.claude.com/docs/en/build-with-claude/effort | **指摘:** ccdv-f第5回Q64と「context editingで1-2件ずつ消去しcache破綻→まとめて消去する下限設定」が酷似。<br>**修正:** D2本来の「工程難度別のreasoning effort配分＋compaction/外部memoryライフサイクル設計」へ全面書き換え（answer位置[3]維持）。 |
| F-55 | `ccar-p` | 第3回 | Q54 | C 解説・事実の誤り | 低 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** ベースライン6.0%・MDE+1.0ppの必要標本は約9,700件/群（計画17万件/群は過大）で、4日目6.0% vs 6.5%のp値も約0.13%（4%と不一致）。<br>**修正:** 計画を各案1万件、4日目の観測を新版7.4%（n≒2,850/群でz≒2.11, p≒3.5%≒4%）へ統計的に整合修正。 |
| F-56 | `ccar-p` | 第3回 | Q65 | F 易しすぎ | 中 | https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf | **指摘:** 4リスク（甲〜丁）の2つ選択で5択化のためoptions[3]だけ「甲と丁」のセット選択肢になっており、形式だけで容易に消去可能だった。<br>**修正:** 5つ目の軽微リスク「戊」（社内wiki転記時の罫線崩れ・数値不変）を問題文へ追加し、options[3]・notes[3]を並列構造化。 |
| F-57 | `ccar-p` | 第4回 | Q12 | E 他試験の混入 | 中 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/multishot-prompting | **指摘:** ccdv-f第3回Q18と「citationsとstructured outputs併用で400→citations維持し1行ずつ出力してcodeで解析」が酷似。<br>**修正:** D2本来の「長文規則＋最高effortでも改善しない境界分類へのfew-shot例3〜4件適用＋effort適正化」へ全面書き換え（answer位置[1]維持）。 |

## 4. 参考観察（今回は未修正・実害軽微なメモ）

- `ccar-f` 第2回 Q2: 公式ガイド Sample 1（前提ツールのプログラム的ゲート）と構造がやや近いが、通信解約法令シナリオへ適応済みのため保留。
- `ccar-f` 第4回 Q9: skillタグは `Structured MCP Error Responses` だが内容は冪等性キー設計（技術的事実は正確）。
- `ccar-f` 第5回 Q65: `--output-format stream-json` を扱う（CCAR-F Out-of-Scope は Streaming API/SSE 実装であり、CLI出力形式自体は `code.claude.com/docs/en/headless` に実在）。
- `ccar-p` 第3回 Q34: `Claude Platform on AWS` は2026年12月公式Docsで実在するが、CCAR-P v1.1 Exam Guide Domain 1 は4基盤（Anthropic API / Bedrock / Vertex / Foundry）を列挙している。
- 一部問題文・選択肢・解説に英数字と日本語間の軽微な半角スペース揺れ（意味・正答への影響なし）。

## 5. 見られなかった範囲と全体の確信度

- **確認済み範囲**: 全1,850問のブラインド解答・正答照合・形式/文字数/位置偏り/重複/公式例題照合、`ccdv-f` / `ccdv-p` / `ccar-f` / `ccar-p` の第2・3回（計600問）の解説全文逐語通読、およびMCP・beta・Claude Code新設定・Messages API新仕様の一次公式ドキュメント照合。
- **未通読（確認が相対的に薄い）範囲**: `ccao-f` 全5回および `ccdv`/`ccar` 第1・4・5回のうち、ブラインド照合一致かつ自動監査・重複・公式例題・用語スキャンでフラグが立たなかった問題の `why` / `notes` / `tip` 細部文章の逐語通読（ブラインド解答および自動不整合・誤字・位置参照切れスキャンは全1,850問で実施済み）。
- **全体の確信度**: **高**。別系統モデル（Gemini）による全1,850問ブラインド一致率 **99.95%**、重点懸念箇所600問の逐語通読、および2026年12月公式Docs照合により、正解反転・並列待ち行列計算誤り・文字欠け・公式例題酷似9問・Out-of-Scope違反・試験間重複8問・`meta.json`ズレを含む計57件を特定し、全件修正・不変条件検証済み。
