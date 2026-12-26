# WezTerm のタブバーに Claude Code・Codex・Grok の利用枠を表示する

Orca の利用枠の表示を参考に、普段使っている WezTerm のタブバー右側にも Claude Code、Codex、Grok の利用状況を並べました。

![WezTerm のタブバーに左から Claude Code、Codex、Grok の利用枠を表示した例](./img/wezterm_agent_usage.png)

見やすいように、普段使っている描画処理にサンプル値を渡して WezTerm で撮影しました。

左から Claude Code、Codex、Grok です。例えば Claude Code の `5h` のところは、5 時間枠の 63% を使っていて、あと 2 時間 17 分でリセットされると読めます。

Claude Code はその隣に 7 日間の使用率も出しています。全部にゲージを付けると横に長くなるので、サービスごとに一番短い枠だけに付けました。

<!-- more -->

## 毎秒更新するのは表示だけ

手元では表示を更新する処理が毎秒走ります。残り時間はリセット時刻さえ分かれば計算できるので、そのたびに各サービスへ問い合わせるのはもったいないです。

そこで、取得と表示を分けました。

- Python で各サービスの利用状況を取得し、`~/.cache/wezterm/agent-usage.json` に書き出す。
- Lua 側では WezTerm の `update-status` でキャッシュを読み、リセット時刻と現在時刻の差から残り時間を計算する。

取得間隔はウィンドウにフォーカスがあるときは 2 分、外れているときは 10 分にしています。隣のウィンドウで作業していてもタブバーは見えるので、取得自体は止めていません。

例えばリセット時刻が 15 時であれば、14 時 30 分に受け取ったデータのままでも、14 時 31 分の時点で残り 29 分と表示できます。

手元の設定では、残り時間を計算するところは以下のようになっています。

```lua
local secs = math.floor(resets_at - os.time())
if secs <= 0 then
    return "now"
end
```

リセット時刻を過ぎたら表示を `now` にします。使用率が実際にいくつになったかは次の取得結果で分かります。

## 利用枠を取得できなかったとき

ちなみに、この記事用に普段の WezTerm を撮ったときはこんな状態でした。

![Claude Code は認証エラーで Codex と Grok は使用率を表示しているタブバー](./img/wezterm_agent_usage_error.png)

Claude Code だけ `HTTP 401 authentication_error` が出ています。取得結果はサービスごとに持っているので、残りの 2 つはそのまま表示できます。Codex のように使用率が 0% の場合とも区別できます。

## キーテーブルの表示が消えないようにする

もう 1 つ困ったのが、元々この場所にキーテーブルや pane の情報を出していたことです。`set_right_status` を別々に呼ぶと、最後に呼んだ側が表示を丸ごと上書きします。

今はキーバインド側の処理から表示用の文字列を返してもらい、利用枠と連結してからまとめて描画しています。

実際の `wezterm.lua` の該当箇所です。

```lua
local agent_usage = require("agent-usage")
local keybinds = require("keybinds")

wezterm.on("update-status", function(window, _pane)
    keybinds.track_active_tab(window)
    agent_usage.update(window, keybinds.status_text(window))
end)
```

`keybinds.status_text(window)` が元々表示していた文字列です。これを `agent_usage.update` の第 2 引数に渡しています。

同じように右側に時計やバッテリー残量を出している場合も、まずは手元の設定で `set_right_status` を呼んでいる箇所を探すと、どこで表示をまとめればいいか分かります。

[WezTerm の設定と取得スクリプト](https://github.com/kokoichi206/dotfiles/commit/d0d20a53cd6ce24796bf6ea1c4b8ff3aecb050bc)
