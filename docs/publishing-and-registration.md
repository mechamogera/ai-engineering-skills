# スキルの公開・登録手順

[README に戻る](../README.md) · [作成・更新の方針](../AGENTS.md)

GitHub への公開と Linux での個人登録は独立した作業です。登録だけなら「Linux での個人登録」から始めます。

## 利用形態ごとの運用方針

- **個人利用**では、原本の作業ツリーをスキル単位でユーザー共通の探索先にリンクする。チームで固定する対象が決まるまでは既存のリンクを維持する。
- **チーム利用**では、方式 B としてスキル実体と `skills-lock.json` を同じ Git 変更に含める。取得・更新担当者だけが Vercel skills CLI 1.12.2 を使う。独自変更があれば更新を止め、原本のライセンスを同梱する。[Phase 2 の検証結果と更新・復元手順](skills-cli/README.md)
- **同名の競合**は導入対象が決まった時点で、その名前だけをプロジェクト単位の配置に切り替える。個人側は原本へのリンク、チーム側は固定版の実体を使う。[Phase 2.5 の比較と確認方法](skills-cli/codex-selection.md)

Windows で検証を再開する場合は、[Phase 3 の開始手順と未検証事項](skills-cli/phase-3.md)を参照する。

## GitHub への公開

1. **公開対象のファイルを確認する。**
   - 機密情報や個人情報が含まれていないことを確認する。
   - `SKILL.md` から参照する関連ファイルも含める。ZIP やコピーで配布するときは、原本ルートの [MIT ライセンス](../LICENSE) を著作権表示ごと同梱し、展開後にも内容を照合する。
2. **GitHubへ公開する。**
   - コミットと Push は、行う操作をユーザーが明示的に依頼した場合に実施する。
   - `git status --short --branch` で対象ブランチと変更範囲を確認し、公開対象だけをステージする。`git diff --cached --check` と `git diff --cached` でステージした変更を確認する。
   - 公開したコミットを特定できるようにする。GitHub の対象ブランチで確認したコミット ID を控える。

## Linux での個人登録

[Codex の探索先とリンク対応](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)に従い、選択したスキルのディレクトリだけを `$HOME/.agents/skills/` にリンクする。親ディレクトリや管理対象外の項目は置き換えない。Windows の登録先は `%USERPROFILE%\.agents\skills\`。以下は Linux 用の手順。

### 1. 原本と既存配置を照合する

原本リポジトリのルートで、対象名を指定する。以下の例は同じ Bash セッションで実行する。

```bash
repo=$(git rev-parse --show-toplevel)
name=technical-article-writing
src="$repo/.agents/skills/$name"
dst="$HOME/.agents/skills/$name"
git rev-parse HEAD
git status --short -- ".agents/skills/$name" LICENSE
ls -ld -- "$src" "$dst"
```

- 原本の `SKILL.md`、関連ファイル、ルートの `LICENSE` を確認する。未コミット変更や未追跡ファイルもリンク経由で見える。
- 既存リンクは `readlink -f -- "$dst"` で確認する。同じ原本なら再登録不要。別のリンク、切れたリンク、想定外のファイルは変更せず停止する。
- 実体ディレクトリなら `diff -ru --no-dereference "$src" "$dst"` で全体を比較する。配置時に追加した `LICENSE` は `cmp "$repo/LICENSE" "$dst/LICENSE"` で別途照合する。
- 差分があれば、Git 履歴から候補コミットを特定し、対象ディレクトリを一時領域へ展開して追加・削除・参照資料・実行権限も含めて照合する。旧版と確認できない差分は独自変更の可能性があるため移行しない。

### 2. 実体を退避してリンクする

既存の実体を照合できた場合だけ、探索先の外に退避する。退避先の絶対パスと照合したコミットを控える。新規登録ではこの退避処理を省く。

```bash
backup=$(mktemp -d "$HOME/.agents/skills-backup-XXXXXXXX") &&
  printf '%s\n' "$backup" &&
  test -d "$dst" && test ! -L "$dst" &&
  mv -T -- "$dst" "$backup/$name"
```

退避失敗時は停止する。配置先が空いていることを確認し、上書きせずにリンクする。

```bash
mkdir -p -- "$HOME/.agents/skills" &&
  test -f "$src/SKILL.md" &&
  ln -sT -- "$src" "$dst" &&
  test "$dst" -ef "$src"
```

### 3. 別プロジェクトで検証する

- 別の Git リポジトリで新しい Codex チャットを開き、対象を選択できることを確認する。[App Server](https://learn.chatgpt.com/docs/app-server#skills) では `skills/list` に別リポジトリの `cwds` と `forceReload: true` を渡す。`scope: user`、`enabled: true`、解決後の `SKILL.md` が原本と同じことを確認する。返却パスはリンク先になる場合がある。
- `references/` などをリンク経由で読み、原本と照合する。検出とファイルの読み取りだけでは、スキル実行時の動作や権限までは保証できない。

## 更新と同名スキルの扱い

- 既存リンクは作業ツリーに追従する。更新前に Git の差分を確認し、更新後は検出を再確認する。新規スキルは利用を決めたものだけ追加する。
- リンク経由の書き込みは原本を変更する。利用先では AI に参照専用と指示し、原本を通常の書き込み許可範囲に加えない。編集は原本プロジェクトで明示的に行い、意図しない変更がないか Git で確認する。
- 同名でも異なる実体ならユーザー版とプロジェクト版が両方検出され得る。同じ実体へのリンクは一覧で一つにまとめられる場合がある。表示順や優先順位に依存しない。
- 競合対策の導入時は、影響する個人プロジェクトを確認し、該当するユーザーリンクだけを探索先から外す。個人プロジェクトのリンクはローカルで Git の追跡対象から除外する。両方のプロジェクトで有効な同名候補が各一件であることと、意図した版が実際に参照されることを別々に確認する。

## 移行前の実体に戻す

上記の変数を設定し、`backup` に記録した退避先を指定する。対象が今回のリンクであることを確認し、リンクだけを外して実体を戻す。リンク作成に失敗して配置先が空なら、最後の移動だけを行う。

```bash
test -n "$backup" && test -d "$backup/$name" &&
  test ! -L "$backup/$name" && test -L "$dst" &&
  test "$(readlink -- "$dst")" = "$src" &&
  unlink -- "$dst" &&
  mv -nT -- "$backup/$name" "$dst"
```

復元後は実体とライセンスを再照合し、別プロジェクトで検出を確認する。原本自体の変更はこの操作では戻らない。
