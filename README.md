# AI Engineering Skills

開発で繰り返す作業の進め方と判断基準を、AI エージェントと共有するための [Agent Skills](https://agentskills.io/specification) 形式のスキル集です。技術選定で何を比較するか、実機試験で何を記録するかなど、毎回説明していた手順を次の仕事でも使える形にまとめています。

[English overview](#english-overview)

## 目次

- [スキル一覧](#スキル一覧)
- [クイックスタート](#クイックスタート)
- [スキル別の利用例](#スキル別の利用例)
- [振り返りとスキルの改善](#振り返りとスキルの改善)
- [スキルの作成・公開・管理](#スキルの作成公開管理)
- [English overview](#english-overview)
- [ライセンス](#ライセンス)

## スキル一覧

| スキル | こんなときに | 利用例 |
| --- | --- | --- |
| [engineering-document-writing](.agents/skills/engineering-document-writing/SKILL.md) | PR や設計書で、判断してほしい点と根拠を伝えたい。 | [PR 説明文の作成](#開発者向けドキュメントの作成) |
| [technical-article-writing](.agents/skills/technical-article-writing/SKILL.md) | 開発メモから、根拠を示せる記事の題材を探したい。 | [記事の企画](#技術記事の執筆) |
| [confluence-safe-update](.agents/skills/confluence-safe-update/SKILL.md) | 共同編集の内容を保ちながら既存ページの一部を更新したい。 | [手順の追記](#confluenceページの安全な更新) |
| [technology-selection](.agents/skills/technology-selection/SKILL.md) | 今の技術を使い続けるか、別の候補に移行するか判断したい。 | [SDK の比較](#技術選定) |
| [operator-assisted-testing](.agents/skills/operator-assisted-testing/SKILL.md) | 複数の端末で、人が操作する順番と判定条件を揃えたい。 | [入力の確認](#人の操作を伴う実機試験) |
| [oss-compliance-review](.agents/skills/oss-compliance-review/SKILL.md) | OSS の利用条件や配布物の表示漏れを確認したい。 | [配布前の確認](#ossライセンスレビュー) |

## クイックスタート

### スキルの配置

利用するエージェントのスキル配置先と読み込み方法を確認し、次のどちらかを選びます。

- **まとめて使う** — リポジトリをクローンまたはダウンロードし、エージェントに [`.agents/skills/`](.agents/skills/) を読み込ませます。
- **必要なものだけ使う** — 例えば技術選定なら、`.agents/skills/technology-selection/` をフォルダーごと配置先にコピーし、リポジトリ直下の [LICENSE](LICENSE) もコピー先の `technology-selection/` に入れます。

`SKILL.md` には作業の手順、`references/` には必要に応じて読むチェックリストや記録例があります。直接ファイルを渡す場合も、参照資料とその他の同梱ファイルを含め、相対パスを保ってください。

### スキルの利用

まずは、対象と制約、今回どこまで進めたいかを伝えます。例えば、次の依頼は追加の資料なしで試せます。

> technology-selection を使って、画像変換を端末内で行う案とクラウドで行う案を比較してください。初回起動時からオフラインで使えることが必須です。まずは候補の絞り込みまでお願いします。

回答では、オフライン必須という条件から候補を絞った理由を確認します。実際にどのスキルを使ったかは、利用環境に実行履歴や選択表示があれば、そこで確認できます。

依頼内容からスキルを選べる環境では、冒頭の「technology-selection を使って」を省いても構いません。自動検出の対応やスキル名の指定方法はエージェントによって異なります。意図したスキルが選ばれない場合は、一覧から該当する `SKILL.md` を開き、参照資料と一緒に渡してください。

## スキル別の利用例

### 開発者向けドキュメントの作成

[engineering-document-writing](.agents/skills/engineering-document-writing/SKILL.md) では、PR 説明文、設計書、技術選定資料、調査・検証報告書を、読み手が判断しやすい順に整理します。

> 検索 API の既定タイムアウトを30秒から5秒に変更しました。明示指定は引き続き優先します。単体テストは成功し、負荷試験は未実施です。5秒が妥当かレビューを依頼する PR 説明文を作ってください。

[文書別ガイド](.agents/skills/engineering-document-writing/references/document-types.md)

### 技術記事の執筆

[technical-article-writing](.agents/skills/technical-article-writing/SKILL.md) では、作業メモや検証結果から記事の題材を選び、草案作成やレビュー対応を進めます。掲載先の指定がなければ Qiita を想定します。技術ブログなど別の媒体も指定できます。

> 添付の検証メモから、初めて CI を導入する人向けに Qiita の記事候補を2つ提案してください。実測値で説明できる点と、公開前に追加確認が必要な点を分けてください。

共有できる資料だけを渡し、最終稿と公開可否は人が判断します。

[レビューチェックリスト](.agents/skills/technical-article-writing/references/review-checklist.md) · [記事作成記録](.agents/skills/technical-article-writing/references/article-record-template.md)

### Confluenceページの安全な更新

[confluence-safe-update](.agents/skills/confluence-safe-update/SKILL.md) では、Confluence Cloud の公開済みページに手順を追記するとき、下書きや他の人の編集と競合しないかを確認します。承認された箇所だけを更新し、反映結果を照合します。

> Confluence の「試験設備の引き継ぎ」に、添付の停止手順を追記する差分案を見せてください。既存の表、マクロ、添付、コメントは維持してください。私が承認するまでは下書き保存も公開もしないでください。

ページの参照や更新には対応する接続と権限が必要です。ライブドキュメントは対象外です。

[更新と照合のガイド](.agents/skills/confluence-safe-update/references/update-and-verification.md)

### 技術選定

[technology-selection](.agents/skills/technology-selection/SKILL.md) では、ライブラリやサービスの採用・移行を検討するときに、必須条件、検証結果、利用料と総費用を比較し、判断理由と見直し条件を残します。

> 画像変換ライブラリを使い続ける案と新しい SDK に移行する案を比較してください。年間利用料に加えて移行と保守の工数も考慮し、選定前に必要な検証と採用後に回せる確認を分けてください。

[選定メモ](.agents/skills/technology-selection/references/decision-record.md)

### 人の操作を伴う実機試験

[operator-assisted-testing](.agents/skills/operator-assisted-testing/SKILL.md) では、機器の操作や目視確認が必要な試験で、担当者ごとの合図や待機時間を整理します。試行ごとに結果を記録し、中断時には再開条件を残します。

> 端末 A の外付けボタンを3回押し、端末 B に入力が3件届くか試験します。最初に各担当者がいつ離席できるかを伝え、両者の準備ができたら操作を一つずつ案内してください。

[進行と再開のメモ](.agents/skills/operator-assisted-testing/references/run-sheet.md)

### OSSライセンスレビュー

[oss-compliance-review](.agents/skills/oss-compliance-review/SKILL.md) では、OSS の採用・更新・再配布にあたり、対象版の条件と実際の利用方法を照合します。

> 商用の画像編集ツールで使っているライブラリを更新したいです。現行版と更新候補のライセンス条件を比較し、必要な表示の変更点を教えてください。

> このプラグインを同梱する前に、配布物の著作権表示と、利用者が対応ソースを入手できるかを確認してください。

調査の深さは、判断に必要な証拠に合わせて選びます。再ビルドは必要な場合に限ります。

- **Level 1** — 対象版のライセンス原文と利用目的を確認します。
- **Level 2** — 直接・間接依存、内包コード、リンク方式や例外条項を調べます。
- **Level 3** — 実際の配布物と、利用者が必要な資料を入手する経路を検証します。

[報告様式](.agents/skills/oss-compliance-review/references/review-report-template.md) に沿った架空の出力例です。

| 対象 | 確認結果 | 次の作業 |
| --- | --- | --- |
| 画像変換部品 2.0 | Level 2。内包ヘッダーに別の著作権表示あり。配布対象かは未確認 | 出荷構成のコンパイル記録を調べ、通知の対象を確定する |

AI は確認できた事実と未確認事項を分けて報告します。契約の解釈や最終的な配布判断は、法務担当者や責任者が行います。

## 振り返りとスキルの改善

1. 実際の業務でスキルを使います。
2. 作業後に「今回のタスクを振り返って」と依頼します。
3. 得られた知見から、別の案件にも使えるものを選び、根拠と適用条件を確認します。
4. 反映したい内容を指定して「この知見をスキルに反映して」と別に依頼します。
5. 次のタスクで更新した手順を使い、改善点を確かめます。

このリポジトリの [作業方針](AGENTS.md) では、振り返りだけを依頼されたときは知見と改善候補を報告し、既存ファイルは変更しません。

## スキルの作成・公開・管理

スキルを追加する場合は、[作成・更新の方針](AGENTS.md) に沿って手順と参照資料をまとめ、一覧と利用例を更新します。GitHub への公開、登録済みの版との比較、Codex へのユーザー共通登録と検出確認は [公開・登録手順](docs/publishing-and-registration.md) を参照してください。

## English overview

AI Engineering Skills is a collection of reusable workflows for AI agents. Each skill pairs instructions with supporting material so you can bring lessons from one engineering task to the next. The detailed guides are in Japanese.

| Skill | Use it to |
| --- | --- |
| [engineering-document-writing](.agents/skills/engineering-document-writing/SKILL.md) | Draft or revise PR descriptions, design docs, technology decisions, and investigation or test reports. |
| [technical-article-writing](.agents/skills/technical-article-writing/SKILL.md) | Turn engineering notes into an evidence-based article for human review. |
| [confluence-safe-update](.agents/skills/confluence-safe-update/SKILL.md) | Propose targeted edits to Confluence Cloud pages, obtain approval and verify the result. |
| [technology-selection](.agents/skills/technology-selection/SKILL.md) | Compare alternatives, costs and trade-offs against your requirements. |
| [operator-assisted-testing](.agents/skills/operator-assisted-testing/SKILL.md) | Coordinate hands-on device tests and record results across runs. |
| [oss-compliance-review](.agents/skills/oss-compliance-review/SKILL.md) | Check license terms, dependencies, shipped files and source access for human review. |

Load [`.agents/skills/`](.agents/skills/) in a compatible agent, or copy one complete skill directory, including its references, and place a copy of the [MIT license](LICENSE) inside it. Follow your agent’s setup instructions. Automatic selection varies by agent, so you can name the skill explicitly, for example “Use technology-selection to compare local and cloud image processing for an offline app.”

See the [examples](#スキル別の利用例) and [publishing and registration guide](docs/publishing-and-registration.md).

## ライセンス

[MIT License](LICENSE)
