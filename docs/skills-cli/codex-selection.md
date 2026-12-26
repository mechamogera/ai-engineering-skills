# Phase 2.5 での Codex の同名スキル検証

2026-12-26、Linux、Desktop 同梱の Codex 0.171.0-alpha.13。対象はローカルの App Server と CLI。Desktop ウィンドウ、クラウド実行、Windows、Aura、実モデルの自動判断は未検証。

## 推奨する配置

[方式 B](README.md) で固定する名前に限り、ユーザー共通の探索先から外す。チーム側は Git 管理した実体、個人側は個人プロジェクト内の同名リンクを使う。他の共通スキルはそのまま残す。初回に個人プロジェクトごとの設定が必要だが、以後は開いたプロジェクトで候補が決まり、毎回の指示や切り替えが不要になる。

- 個人用リンクはローカルの Git 除外設定で管理し、絶対パスを共有しない。既存の実体やリンクを上書きしない。チーム側の親・子ディレクトリやプラグインにも重複がないことを確認する。
- 登録対象を一件に絞ってもスキルの使用自体は保証されない。利用したかの監査には実行履歴や版固有の参照資料を確認する。ファイルへのアクセス制御が必要なら OS やコンテナでも分離する。
- Windows でリンク作成を許可できない場合、個人側も実体で配置するか、専用ユーザー環境を評価する。実機評価までは Linux の結果を転用しない。

## 公式仕様

- [Build skills](https://learn.chatgpt.com/docs/build-skills) は、作業位置からリポジトリルートまでとユーザー共通の探索、シンボリックリンク、同名候補の併存を説明する。ユーザー設定の `[[skills.config]]` は絶対 path で個別、name で同名全件を指定し、後の一致が優先される。bundled の無効化はシステム同梱分が対象。
- [Config basics](https://learn.chatgpt.com/docs/config-file/config-basic) によると、プロジェクト設定は信頼済みのときに読み込まれる。個々の設定が全画面で同じように反映される保証はない。
- [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) は作業指示を渡す仕組み。同名候補を除外する設定ではない。

## 実測と再現条件

使い捨て HOME と空の Git プロジェクトを作る。ユーザーの `~/.agents/skills/version-probe` は最新版へのリンク、プロジェクトの `.agents/skills/version-probe` は固定版の実体とする。両方の SKILL.md に同じ name と description を設定し、本文だけに固定版は FIXED_A73、最新版は LATEST_X91 を入れる。各試験は新しい作業ディレクトリで行う。

1. 専用 HOME の設定でテスト先を trusted にし、対照として untrusted も用意。App Server で `config/read` と `skills/list`（cwds、forceReload）を呼び、パス、scope、enabled を照合する。
2. ユーザー設定とプロジェクトの `.codex/config.toml` を個別に試す。下記のパスは検証 HOME のリンクを解決した実ファイルに置換する。全件指定の試験では path 行を `name = "version-probe"` に替える。

```toml
[[skills.config]]
path = "<解決済みの絶対パス>/SKILL.md"
enabled = false
```

3. CLI は `codex exec --ephemeral -s read-only` を専用 HOME で実行し、Responses 互換のローカル試験受信先をプロバイダーに指定。認証情報を渡さず、最初の POST だけを照合して終了する。明示時は `$version-probe Return the verification code.`、通常文は `Return the verification code.`。本文固有の文字列が初回入力に含まれたかを調べた。実モデルによる後続のファイル読み取り、回答、指示遵守は測定していない。

| 条件 | 実測 |
|---|---|
| 同名のまま | 両方有効。CLI で名前を明示しても本文は両方とも初回入力に入らなかった |
| ユーザー設定で最新版の実パスを無効化 | repo 有効、user 無効。個人プロジェクトでも user 無効。CLI 明示時は固定版本文のみ |
| ユーザー設定で name 無効化 | 固定版も最新版も無効 |
| プロジェクト設定 | trusted の config/read には設定が出るが skills/list は両方有効。リンク、実パス、name、name 無効化後に固定パスを再有効化する例で解消せず。untrusted では設定自体が出なかった |
| AGENTS.md でプロジェクト版を指定 | ルール識別子 AGENT_RULE_K43 が明示・通常文とも初回入力に入った。両候補は残り、両方の本文が初回入力に入らなかった。後から指示に従うかは不明 |
| CODEX_HOME だけ分離 | 共通スキルが残り、明示時に固定版だけを展開できなかった |
| HOME を空にして CODEX_HOME を維持 | 固定版本文だけを展開。通常の HOME を変更すると Git 設定や認証などにも影響する |
| チーム側を別名に変更 | 個人版を残して別名を明示すると固定版本文を展開。実スキルでも CLI の --rename で name が変わり、[ロック](evidence/rename.lock.json)に元の skillName が残った。通常文での誤選択は防げない |
| 共通に同名候補を置かず、各プロジェクトに配置 | 同じ App Server で二つの cwd を順序を逆にして照会しても各一件。並行した CLI の明示試験でチームは固定版のみ、個人は最新版のみ展開 |

[App Server 記録](evidence/app-server.txt)の先頭列 0・1・2 はユーザー設定なし・実パス無効・名前無効。続いて config/read の結果と二つの cwd の照会結果を記録した。PROJECTS は試験ルートの置換名。[CLI 初回入力](evidence/cli-input.json)は識別子の出現数。first と previous は共通リンクあり、capture は共通リンクなしでの並行試験。implicit 以外は名前を明示。pathOccurrences は文字列の出現数であり、有効候補数ではない。初回試験の一部はタイムアウトし、未取得を成功件数に含めていない。

## 運用上の比較

| 方法 | 固定版への限定 | 初期設定・保守 | Windows での見通し |
|---|---|---|---|
| 競合分のみプロジェクト配置 | 候補を限定。日常操作なし | 個人プロジェクトごとに一度 | チームは実体。個人リンクは要確認 |
| 専用 HOME・OS ユーザー | 探索環境を分離 | 認証や設定を別管理。CLI は起動設定で自動化可能 | OS ユーザー分離を検討 |
| ユーザー設定で実パス無効 | 他のプロジェクトにも波及 | 端末ごとに実パス管理 | 個別パスが必要 |
| 別名・AGENTS.md | 競合候補を排除しない | 指示と名称の保守 | テキストで展開可能 |

Desktop ではプロジェクトを開くだけで候補が分かれる配置を優先する。同梱 App Server の確認のみであり、複数ウィンドウのキャッシュや選択 UI の挙動は未確認。CLI では同名共通版を維持したい場合に専用 HOME の起動設定も候補になる。実導入前には両クライアントで同時に開き、通常文で版固有の回答と参照履歴を照合する。
