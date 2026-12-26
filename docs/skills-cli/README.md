# チームでのスキル管理と検証記録

2026-12-26 に Linux x86_64 で検証。チームは [Vercel skills CLI](https://github.com/vercel-labs/skills) 1.12.2 を更新時に限って使い、**方式 B としてスキル実体と `skills-lock.json` を同じ Git 変更に含める**。管理対象の直接編集を避け、独自変更があれば更新を止めることが採用条件。実プロジェクトへの導入は未実施。

- [同名の個人版と固定版の分離検証](codex-selection.md)
- [個人用リンクの登録手順](../publishing-and-registration.md)
- [検証データ](evidence/)（プロジェクトの運用設定ではない）

## チームの運用

1. 更新担当者が専用のクリーンな作業環境で、下記の固定版 CLI を使う。通常の開発者は clone 後に CLI を実行する必要がない。
2. `git status --short --untracked-files=all`、`skills list --json`、`skills check -p --json` を確認する。対象に未保存の独自変更、未追跡ファイル、同名の管理外スキル、想定外の欠落や取得エラーがあれば停止する。更新候補があっても終了コードが 1 になるため、JSON を確認する。
3. 比較 URL と対象ファイルをレビューし、対象名を指定して更新する。新規スキルの自動追加や削除は行わない。固有要件は別名のプロジェクトスキルに置く。
4. ロックの取得元・SHA・ハッシュ、本文、参照資料、実行可能ファイル、追加・削除を確認する。原本ルートの [MIT ライセンス](../../LICENSE) は CLI が取得しない。配布時は該当 SHA の著作権表示と許諾文を例えば `THIRD_PARTY_LICENSES/ai-engineering-skills.txt` に同梱し対象を明記する。単独配布にも含める。
5. Codex の有効な候補が意図したパスの一件だけであることを確認し、実体・ロック・必要なライセンスをまとめて PR にする。問題時はこの変更一式を Git で戻す。初回配布と更新のどちらも通常の開発者による再取得は不要。

方式 A（ロックだけ）も新規復元に成功した。容量は小さいが、各端末に CLI と取得元へのアクセスが必要になり、PR で本文を直接比較できない。方式 B は複製が増える一方、取得元停止時も clone 済みの内容を利用できる。Windows では通常の Git ファイルとして配布できる見込みだが、改行、実行権限、リンクは未検証。現状は専用の同期ツールを作らず、強制停止を自動化する際に限り CI で JSON を判定する。

## Phase 2 の実測

| 試験 | 結果と証跡 |
|---|---|
| 検出と選択 | 6 件を検出。1 件だけの取得と全件配置に成功。[一覧](evidence/all.json)は全件 tracked。[全件ロック](evidence/all.lock.json)に 6 件。SKILL.md 6 件と references 11 件が Git 原本と一致。Codex でも全件 repo・有効 |
| 補助ファイル | ローカル試験用スキルの scripts（755）、バイナリ assets、スキル内 LICENSE が一致。スクリプト自体は未実行 |
| SHA 指定 | [再指定後のロック](evidence/sha-pin.lock.json)では ref と commit が固定。旧 SHA の指定時は main が進んでも up_to_date |
| 通常取得 | [旧ロック](evidence/old.lock.json)で固定し、main 更新後に [outdated と比較 URL](evidence/check.json) を取得。[更新成功](evidence/update.json)後は[現行ロック](evidence/new.lock.json)と現行版に一致 |
| 切り戻し | 旧ロックを戻して frozen 復元。旧版の全 3 ファイルと一致。空の別プロジェクトでも復元成功 |
| 変更の検出 | [一覧](evidence/dirty.json)で modified と untracked を区別。[更新確認](evidence/modified-check.json)で outdated と modified が同時に出た |
| 上書き | [更新結果](evidence/overwrite.json)は updated だが独自変更は消失。非対話では -y なしでも上書き。frozen 復元も変更を消す。別名の管理外スキルは不変 |
| 障害 | 取得元を退避して[終了 1](evidence/failure.json)。既存ファイルとロックは不変。取得元復旧後に実体を退避し旧ロックから復元成功。更新途中の強制終了や複数件の原子性は未確認 |

## 再現手順

Node.js 24.14.1、npm 11.12.1、Git 2.47.3。npm 公式配布物のメタデータ、エントリーポイント、依存、ライセンスを確認し、ライフサイクルスクリプトを無効化した。[package.json](evidence/package.json) と [package-lock.json](evidence/package-lock.json) は再取得用。JSON は一時パスを相対化し、npm ロックの一時ディレクトリ名を置換。failure は混在ログから JSON 部分を抽出した。

実験は専用 HOME、Bubblewrap、外部通信制限、テレメトリ無効の環境で行った。下記は操作の抜粋。**使い捨ての隔離環境だけで実行する**。Bash で空の作業領域を用意し、EVIDENCE にこの資料の evidence、SOURCE に履歴のある原本のパスを渡す。npm 取得後は外部通信を遮断する。実 GitHub の認証・通信は試験していない。

```bash
set -eu
root=$PWD
export HOME="$root/home" DISABLE_TELEMETRY=1 DO_NOT_TRACK=1 CI=1
mkdir home tools project
cp "$EVIDENCE"/package*.json tools/
npm ci --prefix tools --ignore-scripts --no-audit --no-fund
cli="$root/tools/node_modules/.bin/skills"
repo=mechamogera/ai-engineering-skills
old=5828154ac94660c9e38952174387f102740c64e6
new=82d325bbb9e91c912ab465a844ff198374ce31f0
name=technical-article-writing
git clone --bare --no-hardlinks "$SOURCE" source.git
git --git-dir=source.git symbolic-ref HEAD refs/heads/main
git --git-dir=source.git update-ref refs/heads/main "$new"
git config --file "$HOME/.gitconfig" url."file://$root/source.git".insteadOf "https://github.com/$repo.git"
export GIT_ALLOW_PROTOCOL=file GIT_CONFIG_NOSYSTEM=1
cd project
git init -q
"$cli" add "$repo" --list
git --git-dir=../source.git update-ref refs/heads/main "$old" "$new"
"$cli" add "$repo" -a codex -s "$name" -y
cp skills-lock.json ../old.lock
git --git-dir=../source.git update-ref refs/heads/main "$new" "$old"
"$cli" list --json
"$cli" check -p --json || test "$?" = 1
git --git-dir=../source.git diff "$old" "$new" -- ".agents/skills/$name"
# JSON が outdated のみで独自変更や取得失敗がない場合に続行
"$cli" update -p "$name" -y --json
cp ../old.lock skills-lock.json
"$cli" install --frozen-lockfile
mkdir ../expected
git --git-dir=../source.git archive "$old" ".agents/skills/$name" | tar -x -C ../expected
diff -ru "../expected/.agents/skills/$name" ".agents/skills/$name"
```

各追加試験には新しいディレクトリを使う。全件取得は `-s '*'`、SHA 指定は `add "$repo@$old"` に変更する。ローカル取得は補助ファイルを含む SKILL.md の親を add に渡す。独自変更試験は旧版配置後に references の末尾へ識別行を加え、別名の管理外スキルを置き、list、check、update 前後を比較する。障害試験では複製の source.git だけを一時移動する。1.12.2 の install は -y を受け付けない。
