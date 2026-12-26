# Amplify の例外を error.message で判定してハマった話と ktlint での再発防止

Android アプリの minken-mobile で、パスワード変更時にわざと現在のパスワードを間違えると、以下のメッセージが表示されました。

> パスワードの変更に失敗しました

「現在のパスワードが正しくありません」という文言も用意していたのですが、そちらの分岐に入りません。

ログを見ると `NotAuthorizedException` と出ています。コードでも `NotAuthorizedException` を探しています。何が違ったのかという話です。

<!-- more -->

## logcat に出ている文字列と error.message の違い

修正前は、以下のどちらかに当てはまれば現在のパスワードが間違っていると判定していました。

```kotlin
error.message?.contains("NotAuthorizedException") == true ||
  error.message?.contains("incorrect", ignoreCase = true) == true
```

Android 11 の実機で確認したときのログから、該当部分を抜粋します。

```text
NotAuthorizedException{
  message=Failed since user is not authorized.,
  cause=NotAuthorizedException(message=Incorrect username or password.),
  ...
}
```

両方ともログには出ています。ただ、上のコードが読んでいるのはこの部分だけです。

```text
Failed since user is not authorized.
```

先頭の `NotAuthorizedException` は例外の型名です。`Incorrect` が含まれるのは、Amplify がラップした元の例外のメッセージです。大文字と小文字を区別しなくても、見ている場所が違うので一致しません。

## ExpiredCodeException と CodeExpiredException

ほかの認証処理も見直したところ、ユーザー登録の確認画面とパスワードリセット画面に、もう 1 つ見落としがありました。

確認コードの期限切れを判定するために、こちらではクラス名まで見ています。

```kotlin
val className = error::class.java.simpleName
val message = error.message.orEmpty()
```

```kotlin
className.contains("ExpiredCodeException") ||
  message.contains("ExpiredCodeException")
```

当時使っていた aws-auth-cognito 2.31.0 で、AWS SDK の例外が Amplify のどの型に変換されるかを調べると、単語の順番が逆でした。

| どこで見るか | 例外の型名 |
| --- | --- |
| AWS SDK | `ExpiredCodeException` |
| Amplify Android | `CodeExpiredException` |

この場合、クラス名を取得できていても `"ExpiredCodeException"` には一致しません。存在しない型名を文字列で書いてもコンパイルは通ります。

## Amplify の例外型で分類する

今は `:core:auth` の `CognitoAuthFailureMapper.kt` で、Amplify から受け取った例外をアプリ内の分類に変換しています。今回の 2 つに絞ると以下のようになります。

```kotlin
import com.amplifyframework.auth.cognito.exceptions.service.CodeExpiredException
import com.amplifyframework.auth.exceptions.NotAuthorizedException

val Throwable.cognitoFailure: CognitoAuthFailure
  get() = when (this) {
    is CognitoAuthException -> failure
    is NotAuthorizedException -> CognitoAuthFailure.NOT_AUTHORIZED
    is CodeExpiredException -> CognitoAuthFailure.CODE_EXPIRED
    else -> CognitoAuthFailure.UNCLASSIFIED
  }
```

最初の `CognitoAuthException` は、アプリ側ですでに分類した失敗を受け取った場合です。この場合は保持している分類をそのまま返します。

パスワード変更画面では `NOT_AUTHORIZED` なら「現在のパスワードが正しくありません」を表示します。確認コードを入力する 2 画面では、どちらも `CODE_EXPIRED` で期限切れの文言を選びます。

## ktlint で message を使った文字列比較を検出する

同じような判定が複数の画面にあったので、次に `error.message?.contains(...)` と書いたら CI で気づけるようにしました。

ログにメッセージを出したいことはあります。`message` の参照を一律に禁止すると、そういうコードまで引っかかります。

そこで ktlint 1.8.0 のカスタムルールで、次の 2 通りを調べています。

- `message` や `localizedMessage` に対する `contains`、`startsWith`、`matches` などの呼び出し
- `message` や `localizedMessage` と文字列リテラルの `==`、`!=` による比較

例えば `error.message.orEmpty().contains("incorrect")` の場合、外側から順番に式をたどります。

1. 呼び出しているメソッドは `contains` なので、何に対して呼んでいるかを見る。
2. `error.message.orEmpty()` の `orEmpty` は、さらに呼び出し元をたどる対象にしている。
3. `error.message` の末尾が `message` なので違反を報告する。

`?.` を使った呼び出しも拾うため、`DOT_QUALIFIED_EXPRESSION` と `SAFE_ACCESS_EXPRESSION` の両方を対象にしています。

同じ判定を使っている [Life Console の公開実装](https://github.com/kokoichi206/life-console/blob/9854380f51c2a209c28d758d5b5baf658ddc2e37/clients/android/lint-rules/src/main/kotlin/dev/kokoichi/lifeconsole/lintrules/NoErrorMessageStringMatchingRule.kt)では、`refersToMessageProperty()` から式をたどる部分を確認できます。

## 変数名を変えるだけで結果が変わる

このルールを書いても、先ほどの期限切れの判定をすべて検出できるわけではありません。

```kotlin
val message = error.message.orEmpty()
message.contains("ExpiredCodeException")
```

```kotlin
val text = error.message.orEmpty()
text.contains("ExpiredCodeException")
```

この 2 パターンを `ktlint-test` に渡すと、上だけが違反になります。

代入元までたどっているわけではありません。`Throwable` の拡張関数内で `message?.contains(...)` と書いた場合も拾いたいので、単独の `message` という名前も対象にしています。そのため、例外とは無関係な `state.message.contains(...)` も引っかかります。

また、`className.contains("ExpiredCodeException")` はどちらの検査にも該当しません。例外名の取り違えを直したのは `is CodeExpiredException` への変更です。

ルールのテストには、違反を検出する例と通してよい例を両方入れています。

| コード | 結果 |
| --- | --- |
| `error.message?.contains("incorrect")` | 違反 |
| `error.cause?.message?.contains("incorrect")` | 違反 |
| `error.message == "incorrect"` | 違反 |
| `error.message == null` | 通す |
| `error.message ?: "不明なエラー"` | 通す |

[公開しているテストコード](https://github.com/kokoichi206/life-console/blob/9854380f51c2a209c28d758d5b5baf658ddc2e37/clients/android/lint-rules/src/test/kotlin/dev/kokoichi/lifeconsole/lintrules/NoErrorMessageStringMatchingRuleTest.kt)も同じ構成です。

元のパスワード変更のコードに `cause` をたどる処理を足せば、手元のログにある `Incorrect` は拾えます。ただ、今度は各画面で例外の階層や英文の違いを考慮する必要があります。今は画面側で判定するときに、例外のメッセージを読む必要がなくなりました。
