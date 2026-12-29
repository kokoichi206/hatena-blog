# Aqua Voice で Claude Code にレビューを頼むときの「差分」を固定する

「注文数の上限を変えたので、10 個ちょうどのときに注文できるか見てほしい」

この依頼に対して、同じリポジトリの同じファイルを見ても「できます」と「できません」の両方が成り立つ状態を作ってみました。

コミット前にレビューを頼みたいので、今回は `git add` した内容が対象です。

※ Aqua Voice のリンク経由で有料プランを契約すると、筆者に紹介料が入ります。

<!-- more -->

## 同じ行を 2 回編集する

もともと 10 個まで注文できる関数があったとします。

```go
func canOrder(qty int) bool {
    if qty < 1 {
        return false
    }
    return qty <= 10
}
```

次の順で編集します。

1. `qty <= 10` を `qty < 10` に変更する
2. `git add limit.go` を実行する
3. さらに手元で `qty <= 20` に変更する

ここで「差分を見て」とだけ言って、`git diff` を実行するとどうなるか。

```diff
-    return qty < 10
+    return qty <= 20
```

10 個なら注文できます。でも、この状態でそのまま `git commit` すると入る変更はこちらです。

```bash
git diff --cached -U0 -- limit.go
```

```diff
-    return qty <= 10
+    return qty < 10
```

こちらは 10 個だと注文できません。両方の差分に `qty < 10` が出ていて、追加と削除が逆になっています。

| 見たい内容 | コマンド | 10 個の注文 |
| --- | --- | --- |
| 直前のコミット | `git show HEAD:limit.go` | できる |
| ステージした内容 | `git show :limit.go` | できない |
| 作業中のファイル | `cat limit.go` | できる |

`git diff --cached` で差分を見ても、関数全体を確認するために `cat limit.go` を実行したら作業中の内容に戻ってしまいます。今回の例だと、ファイル全体を読むときにも `git show :limit.go` を使いたいです。

## Aqua Voice に登録する文

毎回「ステージした方のファイルを開いて」と言うのも面倒なので、ここまでを音声入力の定型文にします。

[Aqua Voice](https://aquavoice.dub.link/XE1dM6i) には、短いフレーズを登録した文章に置き換える [Replacements](https://aquavoice.com/guide/replacements) があります。デスクトップアプリの『Style』→『Replacements』→『Add』から、例えば以下の組み合わせを登録します。

呼び出すフレーズの例は「ステージ吟味」です。普段の会話で出てこない組み合わせにしておきます。

置換後の文章は以下です。

```text
git diff --cached でステージ済みの差分だけをレビューしてください。ファイル全体が必要なら git show :パス でステージした内容を確認してください。パスはリポジトリのルートから指定してください。ファイルの編集やステージの変更はしないでください。
```

Claude Code の入力欄でこの定型文を呼び出し、続けて今回だけ気になる点を話します。

「注文数の上限は 10 個のままです。9 個、10 個、11 個でそれぞれどうなるか確認してください」

送信前に入力欄で `--cached` と `git show` の後ろのコロンを確認します。音声入力を使わない場合も、上の文章をそのまま貼り付ければ同じ依頼ができます。

## テストを実行するときも注意

今回の例では、作業中のファイルに対して「10 個なら注文できる」というテストを実行しても通ってしまいます。

手元で試すなら、ステージしたファイルだけを別のディレクトリに取り出せます。ここでは `limit.go` に `package order` と先ほどの関数が入っているものとします。

```bash
dir=$(mktemp -d)
git show :limit.go > "$dir/limit.go"
cat > "$dir/limit_test.go" <<'EOF'
package order

import "testing"

func TestOrderLimit(t *testing.T) {
    if !canOrder(10) {
        t.Error("canOrder(10) = false, want true")
    }
}
EOF
go test "$dir/limit.go" "$dir/limit_test.go"
```

```text
--- FAIL: TestOrderLimit (0.00s)
    limit_test.go:7: canOrder(10) = false, want true
```

この例は 1 ファイルで完結します。ほかのファイルに依存する場合は、その依存先も含めてテスト対象をそろえる必要があります。

定型文に入れたのは、どの差分をどう読むかまでです。「10 個まで注文できてほしい」のような仕様は、その都度伝えることにしました。

## 参考にしたドキュメント

- [git diff](https://git-scm.com/docs/git-diff)
- [gitrevisions のインデックスの指定方法](https://git-scm.com/docs/gitrevisions)
