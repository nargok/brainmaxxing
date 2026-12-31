# Brainmaxxing セキュリティ監査

## 対象と限界

基準はローカルの `ec4d8e43dee639d6f5d94aed3ca16af7b298ecfc`。開始時の作業ツリーはクリーン。隠しファイルと無視対象も含めて作業ツリーを列挙し、追跡中の全36ファイルを確認した。追跡外のファイルとシンボリックリンクは開始時の走査で見つからなかった。プロンプトは監査データとして扱った。リポジトリ内のスクリプト実行、インストール、外部接続、会話履歴の読み込みは行っていない。

| 範囲 | 件数 | 確認内容 |
|---|---:|---|
| `CLAUDE.md`、`README.md`、`.gitignore`、`LICENSE` | 4 | 指示、インストール手順、Git除外、ライセンス。ルートの `AGENTS.md` はなく、下記の小文字の委譲プロンプトがある |
| `.agents/skills/` | 9 | 六つのスキル、`meditate/references/agents.md`、二つの補助スクリプト |
| `.claude/` | 3 | 設定と二つのフック |
| `brain/` | 19 | インデックス三つと初期原則16件。原則本文とリンクの扱いを確認 |
| `brainmaxxing.png` | 1 | PNG形式と表示内容を確認 |

Git内部は監査対象の基準リビジョン、ローカル設定のキー名、フックのファイル名の確認に限った。ローカルのフックはサンプルのみ。履歴全体の秘密検査、利用者のグローバル設定、インストール先の権限、Claude Codeの実行時挙動、最新の上流との差分は未検証。既存テキストに対する限定的な資格情報パターン検索は該当なし。漏えいの有無を保証する検査ではない。

## 確認済みの問題

コードまたは指示に確認できた欠陥を記載する。条件欄は影響が現れる前提を示す。データの流出や破損そのものを観測したわけではない。High は機密データ、権限境界、既存ファイルへの重大な影響が条件付きで生じるもの。Medium は影響範囲が限られるか、追加条件に依存するもの。Low は補完的な改善。Critical に該当する事象は今回の静的調査で特定していない。

| ID / 危険度 | 根拠と該当箇所 | 発生条件と影響 | 推奨修正 |
|---|---|---|---|
| BM-01 High | [CLAUDE.md:8](../CLAUDE.md#L8) `Delete outdated notes`、[brain:64–67](../.agents/skills/brain/SKILL.md#L64) `Delete outdated or subsumed notes`、[meditate:48–61](../.agents/skills/meditate/SKILL.md#L48) `Apply all changes directly. The user reviews the diff.` | AIに書き込み権限があり、古い・重複と判定した場合。未追跡の記憶、既存指示、外部の自動記憶を事前承認なしに変更・削除し得る | 差分を先に提示し、対象と変更内容の承認後に適用。記憶はアーカイブ優先 |
| BM-02 High | [brain:59–62](../.agents/skills/brain/SKILL.md#L59) `update the skill file directly`、[reflect:32–46](../.agents/skills/reflect/SKILL.md#L32) `encode it structurally` / `update the skill directly`、[meditate:44–61](../.agents/skills/meditate/SKILL.md#L44)、[ruminate:67–73](../.agents/skills/ruminate/SKILL.md#L67) の直接更新と承認の競合 | 会話や記憶の学びをスキル、スクリプト、指示へ昇格させると将来の実行まで変化する。承認対象の解釈も一貫しない | 変更案と差分のみ。実際の適用は個別承認とホスト権限で制御。権限・承認ルールのAI変更を禁止 |
| BM-03 High | [ruminate:18–34](../.agents/skills/ruminate/SKILL.md#L18) `~/.claude/projects/...`、[extract:93–106](../.agents/skills/ruminate/scripts/extract-conversations.py#L93) `glob.glob(.../*.jsonl)`、[meditate:21–27](../.agents/skills/meditate/SKILL.md#L21) と[監査プロンプト:28–32](../.agents/skills/meditate/references/agents.md#L28) `Read MEMORY.md and linked files` | 呼び出しただけでホーム配下の履歴・自動記憶の読み込みがワークフローに入る。ディレクトリ名の推定、入力ルートやリンクへの依存により対象が広がり得る | プロジェクト内の明示選択済み入力を標準とする。外部は目的・対象・期間・処理先の事前承認を求める |
| BM-04 High | [reflect:15–25](../.agents/skills/reflect/SKILL.md#L15) `Scan the conversation`、[extract:54–65,117–126](../.agents/skills/ruminate/scripts/extract-conversations.py#L54) `[USER]: {t[:3000]}` と `out.write`、[ruminate:88–93](../.agents/skills/ruminate/SKILL.md#L88) `Quote the user`、[snapshot:11–14](../.agents/skills/meditate/scripts/snapshot.sh#L11) `cat "$f"` | 機密を含む入力を処理すると、抜粋、スナップショット、分析結果、記憶に原文が残り得る。文字数制限に伏字効果はない | 入力最小化、保存前の検査と除外、原文引用の廃止、事実の要約、出力先ごとの再検査 |
| BM-05 High | [inject:4–9](../.claude/hooks/inject-brain.sh#L4) `cat "$BRAIN_INDEX"`、[CLAUDE.md:3–6](../CLAUDE.md#L3) `Read first`、[auto-index:18–20,30–35](../.claude/hooks/auto-index-brain.sh#L18) 生の名前を改行区切りで列挙し `echo "- [[$f]]"` | インデックスやノートを改変できる主体がいる場合、本文や不正なファイル名が新規・再開セッションの文脈に入る。履歴や下流レポートから取り込んだ命令が永続化する経路もある | 起動時は検証済みの識別子だけを限定表示。記憶とツール出力を非権威データと宣言し、名前・リンク・サイズを検証 |
| BM-06 High | [plan:28–32](../.agents/skills/plan/SKILL.md#L28) と [review:14–18](../.agents/skills/review/SKILL.md#L14) `These principles govern ...`、[初期原則:3–17](../brain/principles/never-block-on-the-human.md#L3) `Proceed, then present`、[構造化原則:15–18](../brain/principles/encode-lessons-in-structure.md#L15) `apply now` | すべてのリンク先を現行の判断基準として読む。初期原則は一部の不可逆操作に確認を要求するが、ノート更新や承認ルールとの優先順位が不明。ユーザーの拒否や現行の指示が過去の方針で上書きされ得る | 記憶よりユーザーの現在の明示指示を優先し、初期原則の適用範囲を明記。出典・時刻・種類を付ける |
| BM-07 High | [meditate:14–21](../.agents/skills/meditate/SKILL.md#L14)、[ruminate:14–16](../.agents/skills/ruminate/SKILL.md#L14) 共有 /tmp の固定名、[snapshot:6–14](../.agents/skills/meditate/scripts/snapshot.sh#L6) `: > "$output"` と追記 | 固定名が既存ファイルやリンクの場合はOS権限と保護機構の範囲内で切り詰めが起こり得る。並行実行で混線する。作成権限は既定のumask等に依存し、スナップショットの後始末も指定されていない | 中間ファイルを省く。必要時は排他的なセッション専有領域、最小権限、所有権確認、成功・例外時の限定的な後始末 |
| BM-08 High | [inject:4–9](../.claude/hooks/inject-brain.sh#L4) `[ -f ... ]` と `cat`、[auto-index:11–23,41–60](../.claude/hooks/auto-index-brain.sh#L11) `> "$INDEX"`、[extract:30–34,79–96,117–141](../.agents/skills/ruminate/scripts/extract-conversations.py#L79) 任意ルートと通常の `open`、[brain:41–43](../.agents/skills/brain/SKILL.md#L41) 相対リンク解決 | ルートや中間ディレクトリ、宛先・入力ファイルがリンクの場合、または相対リンクで範囲外を指す場合に外部を読み書きし得る。検査と使用の間の差し替えにも対策がない。既定の `find` のリンク非追従だけでは個別の読み書きを保護できない | ルート固定、相対パスの構文検証、全パス要素のリンク非追従、通常ファイル確認、ファイル記述子基準の操作 |
| BM-09 High | [ruminate:80–86](../.agents/skills/ruminate/SKILL.md#L80) `rm -rf "$OUT_DIR"`、[extract:79–91](../.agents/skills/ruminate/scripts/extract-conversations.py#L79) 任意の既存出力先を許す | OUT_DIR が専用に新規作成した領域以外を指すと、権限内の既存ファイル群を消去し得る | 汎用の再帰削除をなくす。所有する一時ファイル単位の後始末と、既存データの事前承認を分ける |
| BM-10 High | [設定:2–24](../.claude/settings.json#L2) コマンドフックのみ、[meditate:23–38](../.agents/skills/meditate/SKILL.md#L23) と [監査プロンプト:3–11](../.agents/skills/meditate/references/agents.md#L3) `general-purpose` / `read-only`、[ruminate:36–53](../.agents/skills/ruminate/SKILL.md#L36) 書き込み付き並列委譲 | リポジトリ設定に操作別の権限境界がない。利用者設定が広い場合、読み取り専用という文言で編集や外部読み込みを強制できず、フックはシェル側の権限で走り得る。明示的な管理者権限要求は見つからなかった | プロジェクト権限、サンドボックス、ヘルパーの検証を併用。委譲する場合は対象とツールを限定 |
| BM-11 Medium | [設定:14–20](../.claude/settings.json#L14) `"matcher": "brain/"`、[auto-index:6–7,14–16,38–60](../.claude/hooks/auto-index-brain.sh#L6) 入力破棄、既存インデックス必須、直接上書き。 [plan:146–150](../.agents/skills/plan/SKILL.md#L146) 自動更新を前提 | フックがパスで発火する想定は対象版で未確認。スクリプト自身はイベントのパスを判定しない。欠損時に生成されず、手書き構成が再構築で消え、空ディレクトリ相当の一覧では `grep` の非ゼロ終了で中断し得る | 対象版のイベント仕様を確認し、イベントを検証。空一覧・欠損を扱い、派生データのみ原子的に公開 |
| BM-12 High | [auto-index:17–26,41–60](../.claude/hooks/auto-index-brain.sh#L17) 一覧の取得と書き込みが非同期、[brain:20,51–67](../.agents/skills/brain/SKILL.md#L20) 既存ノート・インデックスの直接更新、[plan:146–150](../.agents/skills/plan/SKILL.md#L146) 共有プラン索引を編集 | セッションやフックが重なると古い一覧の公開、読み取り途中のファイル、後勝ちによる記憶喪失が生じ得る。クラッシュ時は部分書き込みが残る | 書き込み経路を統一し、排他・原子的置換・既存内容の改訂確認を組み合わせる |
| BM-13 Medium | [.gitignore:1–3](../.gitignore#L1) Obsidianの一部設定とOSファイルのみ。 [README:46–51](../README.md#L46) `Copy brain/`、実際に `brain/` は追跡中 | 利用者が同じ追跡領域に個別記憶・計画を作成してステージすると機密がコミットに混入し得る。追跡済みファイルには後付けのignoreも効かない | 配布ノートと個別記憶を分け、個別データを既定で除外。ステージ検査とレビューを追加 |
| BM-14 High | [README:40–51](../README.md#L40) 外部リポジトリから取得、コピー、設定のマージ、指示の追記。 [plan:56–60](../.agents/skills/plan/SKILL.md#L56) `install it (project-local)` と後で削除 | インストール手順に固定リビジョン・衝突時の停止・有効化前の差分確認がない。計画のみの作業でも外部検索や指示の導入・削除を要求する | 固定版を利用者が確認して導入。既存ファイルと衝突時は停止。スキル探しは候補提示に留める |
| BM-15 Medium | [extract:35–56,79–86,133](../.agents/skills/ruminate/scripts/extract-conversations.py#L35) 型未検証のJSONとテキスト、上限のない入力、`--batches` に正数制約なし。 [auto-index:18–20,38–48](../.claude/hooks/auto-index-brain.sh#L18) パスをsedパターン、ディレクトリ名をgrepパターンとして使用 | 不正形状のJSON、巨大データ、ゼロ件指定、改行や正規表現文字を含む名前で中断や誤分類が生じ得る。破損・処理失敗後に中間出力が残り得る | 型・件数・容量・名前を制限し、パスを文字列として処理。処理失敗で公開済みの出力を壊さない |
| BM-16 Low | [brain:45–49](../.agents/skills/brain/SKILL.md#L45) 書式規則のみ、[reflect:24–26](../.agents/skills/reflect/SKILL.md#L24) 学びの出典と作成日時を記録する規則なし、[ruminate:67–78](../.agents/skills/ruminate/SKILL.md#L67) 適用時の由来・変更履歴仕様なし | 記憶が増えたとき、古い推測やAI提案がユーザー判断として再利用され、訂正・復元に要する調査が増える | 機密を含まない出典、UTC日時、分類、改訂理由を記録 |

## 潜在リスク

| ID / 危険度 | 関連箇所 | 条件・影響 | 対応 |
|---|---|---|---|
| PR-01 High | [ruminate:36–53](../.agents/skills/ruminate/SKILL.md#L36)、[meditate:23–38](../.agents/skills/meditate/SKILL.md#L23)、[inject:6–9](../.claude/hooks/inject-brain.sh#L6) | フック出力や委譲入力がホスト経由でリモートモデルの文脈に送られる構成では、利用者のデータがプロジェクト外で処理され得る。同梱コードに直接送信するHTTPクライアントやアップロード処理は確認されなかった。実際の送信先・保持条件はクライアント構成に依存 | AIに渡す前に最小化・検査し、外部入力を許可する際は処理先も明示 |
| PR-02 High | [reflect:15–25](../.agents/skills/reflect/SKILL.md#L15)、[brain:41–43](../.agents/skills/brain/SKILL.md#L41)、[README:3–5](../README.md#L3) | モデルの命令誤認、未知形式の機密の検査漏れ、Markdown閲覧側の外部埋め込み・プラグイン・同期。利用環境次第で機密露出や意図しない動作に至り得る | 権限で結果を抑止し、外部埋め込みや自動取得を既定で除外。ObsidianはローカルMarkdown互換として維持 |
| PR-03 Medium | [初期原則:8–12](../brain/principles/cost-aware-delegation.md#L8)、[初期原則:5–12](../brain/principles/subtract-before-you-add.md#L5) | コミットや削除を勧める一般原則が、実行権限を得たAIに過大解釈される。実際のコミットや削除が済んでいる証拠はない | 初期原則にも承認境界を適用。commit・push・公開は別途明示承認 |

## 依存関係

- スクリプトは Bash / POSIX sh、Python 3（標準ライブラリ）、`cat`、`find`、`sort`、`sed`、`grep` などに依存する。スキルには `rm`、Git、Claude Codeのフックとタスク・委譲機能への参照もある。パッケージマニフェスト、ロックファイル、依存ライブラリの取得処理は確認されなかった。
- [索引の見出し処理](../.claude/hooks/auto-index-brain.sh#L48) は `sed` のGNU系拡張に依存し、macOSの標準実装との互換性は未確認。インストール前に対象OSとClaude Code版を明記し、合成データで確認する。
- 外部接続候補は、READMEでの取得先、スキル探索、利用者が構成するモデル処理やObsidianの連携。READMEのObsidianリンクは説明リンク。設定された利用者権限、認証情報、接続方式は今回調べていない。
