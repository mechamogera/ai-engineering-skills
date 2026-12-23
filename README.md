# AI Engineering Skills

AI 駆動エンジニアリングで使うスキルを、再利用可能な形で管理・公開するリポジトリです。各スキルは Agent Skills 形式で記述しています。

## スキル一覧

| スキル | 用途 |
| --- | --- |
| [technical-article-writing](.agents/skills/technical-article-writing/SKILL.md) | 技術業務から記事候補を見つけ、根拠の確認、草案作成、レビュー対応、人間による公開判断、知見の再利用までを支援する。Qiita を主な掲載先とし、他の技術メディアやブログにも使える。 |
| [confluence-safe-update](.agents/skills/confluence-safe-update/SKILL.md) | Confluence Cloud の既存ページを、差分提示、人間の承認、競合確認、部分更新、反映後の照合を通じて更新する。下書きや既存のマクロ、添付、コメント、レイアウトを保護する手順を含む。 |
| [technology-selection](.agents/skills/technology-selection/SKILL.md) | ライブラリやクラウドサービスなどの選定で、必須条件、検証結果、利用料と総費用を比較し、判断理由と再評価の条件を記録する。 |
| [operator-assisted-testing](.agents/skills/operator-assisted-testing/SKILL.md) | 人の操作が必要な実機試験で、端末ごとの役割、操作の合図、離席条件、中断・再開の手順を整理し、試行ごとに結果を記録する。 |
| [oss-compliance-review](.agents/skills/oss-compliance-review/SKILL.md) | OSS の採用・更新・再配布時に、対象版の条件、内包コード、対応ソースと配布物を証拠に基づいて調べる。 |

## 使い方

利用するエージェントで、このリポジトリの `.agents/skills/` を読み込むか、対応するスキル配置先に対象スキルのディレクトリをコピーします。配置方法はエージェントによって異なります。スキルを直接読み込ませる場合は、`SKILL.md` と相対パスで参照する `references/` を一緒に渡してください。[Agent Skills 公式仕様](https://agentskills.io/specification)

依頼には、共有できる作業メモや一次情報、想定読者、掲載先、支援してほしい段階を添えると始めやすくなります。

> technical-article-writing を使って、この共有可能な作業メモから Qiita の記事候補を出してください。各候補について、確認済みの根拠と公開前に確認する事項も整理してください。

> confluence-safe-update を使って、架空プロジェクト「紙の天文台」の既存ページ「試験設備の引き継ぎ」に停止手順を追記する差分案を示してください。既存の表・添付・コメントを維持し、承認を受けてから反映してください。

> technology-selection を使って、現行の画像変換ライブラリを継続する案と新しい SDK に切り替える案を比較してください。初回からオフラインで使えることが必須です。選定前に必要な検証と、採用後に確認できる項目を分けてください。

> operator-assisted-testing を使って、端末 A で外付けボタンを 3 回押し、端末 B に入力が 3 件届くか確認する試験を案内してください。操作の合図と、担当者ごとにいつ離席できるかを先に伝えてください。

「今回のタスクを振り返って」では、知見と改善候補を報告します。スキルへの反映を希望する場合は、対象の知見を示して「この知見をスキルに反映して」と依頼してください。

### OSS の導入・更新・配布前の確認

開発者やリリース担当者が、依存に隠れた第三者コードや、配布物と提供ソースの食い違いを調べるためのスキルです。上記の方法で `.agents/skills/oss-compliance-review/` を参照資料ごと配置し、単体コピー時はリポジトリ直下の [LICENSE](LICENSE) もスキル内に同梱します。スキル名を指定せず、利用予定と対象を添えて依頼できます。

> このライブラリを商用の画像編集ツールに組み込めますか？ 前の版からライセンス条件が変わったかも確認してください。

> このプラグインを同梱する前に、配布物と対応ソースの入手方法を確認してください。

Level 1 は対象版の原文と用途、Level 2 は依存・内包・リンク、Level 3 は配布物と提供経路を確認します。リスクに応じて深さを選び、再ビルドは必要な場合に限ります。

架空の出力例

| 対象 | 確認結果 | 次の作業 |
| --- | --- | --- |
| 画像変換部品 2.0 | Level 2。内包ヘッダーに別の表示を確認。配布対象かは未確認 | 出荷構成のコンパイル記録を調べ、通知の対象を確定する |

AI は閲覧できた証拠と未確認事項を整理します。契約の解釈や最終的な配布判断は、根拠をもとに法務担当者や責任者が行ってください。

## スキルの公開・登録手順

### 目的

GitHubで管理するスキルをCodexのユーザースコープに登録し、複数のプロジェクトで再利用できるようにする。

### 手順と判断基準

1. **公開対象のファイルを確認する。**
   - 機密情報や個人情報が含まれていないことを確認する。
   - `SKILL.md` から参照する関連ファイルも含める。
2. **GitHubへ公開する。**
   - コミットと Push は、行う操作をユーザーが明示的に依頼した場合に実施する。
   - `git status --short --branch` で対象ブランチと変更範囲を確認し、公開対象だけをステージする。`git diff --cached --check` と `git diff --cached` でステージした変更を確認する。
   - 公開したコミットを特定できるようにする。GitHub の対象ブランチで確認したコミット ID を控える。
3. **登録済みのスキルを確認する。**
   - Codexのユーザースコープに同名のスキルが存在するか確認する。
   - 存在する場合は、今回公開したコミットの対象スキルと差分を比較する。
   - 意図しない変更が失われないよう、差分を確認してから更新を判断する。
4. **Codexのユーザースコープに配置する。**
   - 今回公開したコミットの対象スキルを登録する。
   - `SKILL.md` だけでなく、参照ファイルを含むディレクトリ単位で配置する。このリポジトリの `LICENSE` を添え、登録したファイルがコピー元と一致することを確認する。
   - 配置先は `$HOME/.agents/skills/`。Windows では `%USERPROFILE%\.agents\skills\` に置く。[Codex のユーザー共通スキル配置先](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
5. **別のプロジェクトで検出を確認する。**
   - ユーザースコープのスキルとして検出できることを確認する。
   - 別の Git リポジトリで新しい Codex チャットを開き、`$technical-article-writing` のように対象スキルを選べることを確認する。Codex App Server の `skills/list` で確認する場合は、別リポジトリの作業ディレクトリを渡し、`scope: user`、`enabled: true`、ユーザー共通フォルダ内の `SKILL.md` のパスを確認する。[Codex App Server のスキル確認手順](https://learn.chatgpt.com/docs/app-server#skills)

### 登録の完了条件

- GitHubに公開対象のファイルが反映されている。
- 登録したスキルのコミットを特定できる。
- 参照ファイルを含めてスキルが登録されている。
- 別のプロジェクトからユーザースコープのスキルとして検出できる。

スキルの検出確認と、実際のタスクで期待どおりに動作することの確認は区別する。後者は実際の利用を通じて確認する。

### 今後の改善

スキルの追加・更新が増え、公開、登録、差分確認、動作確認を繰り返すようになった場合は、一連の手順のスキル化を検討する。

## English overview

This repository maintains and shares reusable skills for AI-driven engineering. Its first skill, `technical-article-writing`, helps turn engineering work into evidence-backed technical articles. It covers topic discovery, verification and disclosure checks, drafting, review triage, human publication decisions, and reusable lessons. Qiita is the primary publishing destination, and the workflow also works for other technical publications.

`confluence-safe-update` helps update existing Confluence Cloud pages. It ties human approval to a proposed diff and the page state, checks for concurrent edits, and verifies the published result and preserved content. For example, use it to propose a shutdown step for the fictional Paper Observatory project's Test Equipment Handover page, then apply the approved edit.

`technology-selection` helps teams decide whether to keep or replace a library, SDK, cloud service, or development tool. It separates required checks from follow-up testing, compares service fees and total costs, and records the reasons for a decision and when to revisit it.

`operator-assisted-testing` helps coordinate hands-on device tests. It clarifies who operates each device, when to pause or resume, and how to record each run. For example, ask it to guide three button presses on device A, check that device B receives all three inputs, and explain when each operator can step away.

`oss-compliance-review` helps developers and release teams check a dependency before adoption, upgrade or redistribution. Install the skill directory with its references, include the repository’s [LICENSE](LICENSE) when copying it separately, and ask “Can we ship this plugin?” It checks the exact terms (Level 1), embedded dependencies (Level 2) or delivered artifacts and source access (Level 3) as needed. It reports evidence and gaps for human review. Contract interpretation and release decisions remain with the responsible reviewers.

## ライセンス

[MIT License](LICENSE)
