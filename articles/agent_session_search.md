# Claude Code と Codex の過去の会話をまとめて検索して再開する

前に何を話したかはうっすら覚えていても、Claude Code と Codex のどっちで話したかまでは覚えていません。どちらから頼んでも両方のログを探し、続きから作業したいときは resume コマンドも出してもらうようにしました。

<!-- more -->

## Claude Code で自分の発言を探す

例えば「タブバー」と書いたセッションを探したい場合、ログ全体を検索すると AI が読んだファイルの内容まで引っかかります。

手元の Claude Code では `~/.claude/projects/<プロジェクト>/<セッション ID>.jsonl` に会話が残っています。対象プロジェクトのログのうち、`type` が `user` の行を見ます。

ただ、この中にはツールの実行結果も入っています。`message.content` が配列の場合は `text` のブロックだけを取り出します。

```sh
jq -r '
  select(.type == "user") | .message.content |
  if type == "array" then .[] | select(.type == "text") | .text
  else . end
' "$session_file" | grep -F 'タブバー'
```

`session_file` は調べたい JSONL ファイルのパスです。サブエージェント用のディレクトリまで再帰的に探すと、親から渡した依頼文も拾うので除いています。

## Codex で user を検索すると AGENTS.md まで出てくる

Codex 側で気をつけたのは保存場所と圧縮の有無です。手元では以下の両方にログがあります。

- `~/.codex/sessions/YYYY/MM/DD/`
- `~/.codex/archived_sessions/`

アーカイブしたセッションは直近のものでも後者に移るので、日付で絞って探すときにも両方を見ます。また、平文の `.jsonl` と圧縮された `.jsonl.zst` が混在しているので、`zstd -dcqf` を通してから jq に渡しています。

Codex の `response_item` にある user メッセージには環境情報も混ざるので、自分の依頼を探すときは `event_msg` を見ます。

| payload.type | 取り出す箇所 |
| --- | --- |
| `item_completed` | `item.type` が `UserMessage` のときの `item.content` 内のテキスト |
| `user_message` | `message` |

さらに、同じセッションが複数のファイルに分かれている場合があります。`session_meta` の `payload.id` でまとめておくと、再開候補に同じ会話が何度も出てこなくなります。

## 続きから作業する

候補には日時と最初の依頼、作業ディレクトリを並べてもらいます。再開するときは、そのプロジェクトに移動してから該当する方を実行します。

```sh
claude --resume <session-id>
codex resume <id>
```

Claude Code はファイル名から拡張子を除いたもの、Codex は先ほどの `payload.id` を使います。毎回保存場所から説明するのは面倒なので、ここまでをスキルにまとめました。

[search-past-sessions の変更](https://github.com/kokoichi206/dotfiles/commit/4a322536d354845f6b8070ac18a7e9fddd3f1550)
