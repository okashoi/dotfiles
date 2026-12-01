# dotfiles

[chezmoi](https://www.chezmoi.io/) で管理する。ソースは `home/` の下にある（`.chezmoiroot`）。

## 新しいマシンへの導入

```sh
git clone https://github.com/okashoi/dotfiles.git ~/Projects/src/github.com/okashoi/dotfiles
chezmoi init --source ~/Projects/src/github.com/okashoi/dotfiles
chezmoi apply
```

`chezmoi init` で次を聞かれ、答えは `~/.config/chezmoi/chezmoi.toml` に保存される。このファイルは git 管理外。

- このマシンの用途（`work` / `personal`）
- 仕事用の場合、仕事用の git のメールアドレスと、そのアドレスを使う ghq のディレクトリ（カンマ区切り。例: `github.com/example-corp,github.com/example-group`）

chezmoi は、macOS では `brew install chezmoi`、Linux では `sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin` で入れる。

## 日々の使い方

- 設定はリポジトリ側（`home/` の下）で編集し、`chezmoi apply` で `~` に書き出す。`chezmoi diff` で書き出す前の差分を見られる。
- `~` 側のファイルが前回の書き出しのあとに書き換えられていると、`chezmoi apply` は上書きしてよいか確認する。
- パッケージは、一覧が変わったときだけ `chezmoi apply` が入れる。dotfiles だけを書き出すときは `chezmoi apply --exclude=scripts`。
  - macOS: `home/dot_Brewfile`（`brew bundle --global`）
  - Linux: apt で入れるものは `home/.chezmoidata/packages.yaml`、apt にない CLI ツールは `home/dot_config/mise/config.toml`（mise）
- そのマシンだけで使うパッケージは、Git 管理外のファイルに書く。
  - macOS: `~/.Brewfile.local` に Brewfile の書式で書く。`~/.Brewfile` が読み込むので `brew bundle cleanup --global` の対象にならず、変えたときは `chezmoi apply` が入れる。
  - Linux: `~/.config/mise/conf.d/*.toml` に mise の書式で書き、`mise install` で入れる。
- そのマシンだけで接続する ssh のホストは、Git 管理外の `~/.ssh/config.local` に書く。`~/.ssh/config` が読み込む。
- OS や用途による違いは、テンプレート（`*.tmpl`）の中で `.chezmoi.os` と `.role` で分岐する。書き出さないファイルは `home/.chezmoiignore` に書く。
- `~/.claude/settings.json` は Claude Code が `/model` などで書き換えるので、既存の内容に `home/.chezmoitemplates/claude-settings.json` のキーだけをマージする。そこから消したキーは `~` 側に残るので、手で消す。
- Claude Code の skill は、公開してよいものだけを `home/dot_claude/skills/<skill 名>/` に置く。公開しないものは `~/.claude/skills/` に直接置き、Git では管理しない。chezmoi はリポジトリにないファイルを消さないので、両方が同じディレクトリに並ぶ。`chezmoi add ~/.claude/skills` のようにディレクトリごと追加すると公開しない skill まで入るので、skill のディレクトリを 1 つずつ追加する。

## コミットしない情報

- 公開したくないが秘密ではない値（仕事のメールアドレス、取引先の組織名）は、`~/.config/chezmoi/chezmoi.toml` の `[data]` に置き、テンプレートから参照する。git には残らないので、1Password の Secure Note などに控えておく。
- トークンやパスワードはファイルに書かず、1Password から読む。テンプレートでは `{{ onepasswordRead "op://<vault>/<item>/<field>" }}`、シェルでは `op read` / `op run` を使う。`gh` のように資格情報を OS のキーチェーンに保存するツールは、その仕組みに任せる。
