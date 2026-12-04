# AI Engineering Skills

AI 駆動エンジニアリングで使うスキルを、再利用可能な形で管理・公開するリポジトリです。各スキルは Agent Skills 形式で記述しています。

## スキル一覧

| スキル | 用途 |
| --- | --- |
| [technical-article-writing](.agents/skills/technical-article-writing/SKILL.md) | 技術業務から記事候補を見つけ、根拠の確認、草案作成、レビュー対応、人間による公開判断、知見の再利用までを支援する。Qiita を主な掲載先とし、他の技術メディアやブログにも使える。 |

## 使い方

利用するエージェントで、このリポジトリの `.agents/skills/` を読み込むか、対応するスキル配置先に対象スキルのディレクトリをコピーします。配置方法はエージェントによって異なります。スキルを直接読み込ませる場合は、`SKILL.md` と相対パスで参照する `references/` を一緒に渡してください。[Agent Skills 公式仕様](https://agentskills.io/specification)

依頼には、共有できる作業メモや一次情報、想定読者、掲載先、支援してほしい段階を添えると始めやすくなります。

> technical-article-writing を使って、この共有可能な作業メモから Qiita の記事候補を出してください。各候補について、確認済みの根拠と公開前に確認する事項も整理してください。

「今回のタスクを振り返って」では、知見と改善候補を報告します。スキルへの反映を希望する場合は、対象の知見を示して「この知見をスキルに反映して」と依頼してください。

## English overview

This repository maintains and shares reusable skills for AI-driven engineering. Its first skill, `technical-article-writing`, helps turn engineering work into evidence-backed technical articles. It covers topic discovery, verification and disclosure checks, drafting, review triage, human publication decisions, and reusable lessons. Qiita is the primary publishing destination, and the workflow also works for other technical publications.

## ライセンス

[MIT License](LICENSE)
