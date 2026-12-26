# ktlint カスタムルールの作り方：Android の feature 層だけで特定の import を禁止する

現在開発中の Android アプリでは、ログイン画面でもパスワード変更画面でも Amazon Cognito を使っています。

Amplify を使うにあたり、どちらの画面でもライブラリの返す `NotAuthorizedException` を考慮する必要があります。<br>
ただ、なるべく外部ライブラリの依存を直接複数箇所で持つのはメンテナンスコスト的に避けたい思いがあり、一度 domain モデル（のエラー等）に変換した上で feature 層から呼ぶような設計をとっていました。

これを AI Agent が守ってくれるかどうかは skill の "お祈り" に書いて運用していたのですが、ktlint で決定論的に検出するようにしてみたのでその共有です。

具体的には、以下の import です。

```kotlin
import com.amplifyframework.auth.exceptions.NotAuthorizedException
```

これを ktlint でライブラリの依存を閉じ込めたパッケージ**以外**で import してないかを検出するようにしました。

<!-- more -->

## 例外を分類する場所と表示する文言を決める場所

きっかけは、パスワード変更画面で現在のパスワードを間違えても「パスワードの変更に失敗しました」としか表示されなかったことです。

当時は例外の `message` に `NotAuthorizedException` や `incorrect` が含まれるかを調べていました。<br>
実機で取れた文字列は `Failed since user is not authorized.` で、どちらの条件にも当てはまりません。

そこで、Amplify が返す例外の型を見て、アプリ内で使う `CognitoAuthFailure` に変換する処理を `:core:auth` にまとめました。`Throwable.cognitoFailure` の分岐を一部抜粋します。

```kotlin
is NotAuthorizedException -> CognitoAuthFailure.NOT_AUTHORIZED
is InvalidPasswordException -> CognitoAuthFailure.INVALID_PASSWORD
```

ここで「現在のパスワードが正しくありません」という文言まで決めてしまうと、ほかの画面で困ります。同じ `NOT_AUTHORIZED` でも、操作によってユーザーに伝えたいことが違います。

| 操作 | 画面での扱い |
| --- | --- |
| ログイン | ログイン情報が正しくない |
| パスワード変更 | 現在のパスワードが正しくない |
| ユーザー登録の確認 | すでに確認済み |

例えば `ChangePasswordViewModel` では以下のようにしています。

```kotlin
private fun mapChangePasswordError(
  error: Throwable,
): Int = when (error.cognitoFailure) {
  CognitoAuthFailure.NOT_AUTHORIZED -> R.string.change_password__error_incorrect
  CognitoAuthFailure.INVALID_PASSWORD -> R.string.change_password__error_policy_violation
  else -> R.string.change_password__error_general
}
```

これで画面側は Amplify の例外型を知らずに済みます。ただし、コンパイルが通る場所では、次に画面を追加する人がまた `is NotAuthorizedException` と書けてしまいます。

そこで、例外型を各画面で個別に分類し始めたら、import の時点で気づけるようにしました。<br>
元の `error.message?.contains(...)` は import がなくても書けるので、そちらは別のルールで検査しています。

## 禁止する場所とパッケージを .editorconfig に書く

`android/.editorconfig` の設定です。記事では独自プロパティの接頭辞を `app` に置き換えています。

```editorconfig
[feature/**.kt]
app_forbidden_import_prefixes = com.amplifyframework.auth.exceptions, com.amplifyframework.auth.cognito.exceptions
```

ポイントは、ファイルの場所と import 先を別々に指定することです。どのファイルに適用するかは .editorconfig のセクションに任せます。ルール側では、そのファイルに対して渡された禁止リストだけを見ます。

例えば、以下の 2 行はどちらも feature 層で違反になります。

```kotlin
import com.amplifyframework.auth.exceptions.NotAuthorizedException
import com.amplifyframework.auth.cognito.exceptions.service.UserNotFoundException
```

2 行目は `service` が 1 階層入っています。配下のパッケージもまとめて禁止するため、パッケージ名を境界とした前方一致で判定しています。

## AI エージェントに任せるほど決定論的なチェックを増やしたい

Claude Code や Codex に画面の実装を頼むとき、AGENTS.md や CLAUDE.md に「認証エラーの分類には `error.cognitoFailure` を使う」と書いておくことはできます。<br>
ただ、実装を頼むたびに守ってくれるとは限りません。<br>
別の AI にレビューを頼んでも、毎回同じ違反を指摘してくれる保証はありません。

一方、今回の「このディレクトリでこのパッケージを import しているか」は、コードと設定、ktlint とルールのバージョンが同じなら毎回同じ結果になります。<br>
AI エージェントに実装を任せる範囲が広がるほど、こういう決定論的なチェックを増やしておきたいと思っています。

もう 1 つ工夫したのが、違反時のメッセージです。<br>
例えば、feature 層で `NotAuthorizedException` を import すると、今回のルールは以下のメッセージを返します。

```text
この階層では import できない: com.amplifyframework.auth.exceptions.NotAuthorizedException（禁止設定: com.amplifyframework.auth.exceptions。理由と代替は android/lint-rules/docs/no-forbidden-import.md）
```

最後に付けたパスをたどると、なぜ画面側で例外を分類しないのか、代わりにどう書くのかがコード例付きで分かります。

これなら、AI エージェント自身が lint の出力からドキュメントを開き、`is NotAuthorizedException` で分岐していた箇所を `error.cognitoFailure` を使う形に直せます。あとは `android/` で CI と同じ `./gradlew ktlintCheck` を実行すれば、禁止 import が残っていないかを確認できます。

もちろん、ログイン画面とパスワード変更画面でそれぞれ適切な文言を選べているかは、このルールでは分かりません。そこは画面ごとのテストやレビューで確認します。

## 公開コードで同じルールを試す

ここからは、手元で試せるように、同じ仕組みを使っている [Life Console の lint-rules](https://github.com/kokoichi206/life-console/tree/9854380f51c2a209c28d758d5b5baf658ddc2e37/clients/android/lint-rules) を使います。<br>
こちらは Android ウィジェットの入力や認証を外部ブラウザに任せているため、アプリ側で WebView や通信ライブラリの import を禁止しています。

| 対象 | バージョン |
| --- | --- |
| ktlint | 1.8.0 |
| ktlint-gradle | 14.0.1 |
| Kotlin | 2.2.21 |
| Gradle | 8.13 |
| Java | 17 |

ここで作るのは ktlint のルールです。<br>
Android Lint の独自 `Detector` とは別で、Kotlin の構文を検査します。

以降のパスは、特記がなければ `clients/android/` からの相対パスです。

### Life Console の .editorconfig

ウィジェットの実装で次の import が追加されたら、lint を失敗させます。

```kotlin
import android.webkit.WebView
import java.net.URL
```

禁止対象はルール本体に埋め込まず、`.editorconfig` の独自プロパティにしました。アプリのソースだけに設定しています。

```editorconfig
[app/src/**.kt]
life_console_forbidden_import_prefixes = android.webkit, java.net, javax.net, okhttp3, retrofit2
```

`android.webkit` を設定した場合、`android.webkit.WebView` や `android.webkit.*` を検出します。名前が似ている `android.webkitextra.SomeClass` は対象外です。

単純な文字列の前方一致では、後者まで巻き込んでしまいます。完全一致、またはプレフィックスの直後が `.` であることを条件にしました。

## Rule で import の構文を調べる

[NoForbiddenImportRule.kt](https://github.com/kokoichi206/life-console/blob/9854380f51c2a209c28d758d5b5baf658ddc2e37/clients/android/lint-rules/src/main/kotlin/dev/kokoichi/lifeconsole/lintrules/NoForbiddenImportRule.kt) は `Rule` を継承し、ルール ID を `life-console:no-forbidden-import` として登録しています。

独自プロパティは `EditorConfigProperty<String>` で定義します。プロパティ名は `life_console_forbidden_import_prefixes`、既定値は空文字です。これを `Rule` の `usesEditorConfigProperties` に渡しておきます。

ファイルの検査が始まるときに、カンマ区切りの設定をリストにします。

```kotlin
override fun beforeFirstNode(editorConfig: EditorConfig) {
    forbiddenPrefixes =
        editorConfig[FORBIDDEN_IMPORT_PREFIXES_PROPERTY]
            .split(",")
            .map { it.trim() }
            .filter { it.isNotEmpty() }
}
```

検出の中心は `beforeVisitChildNodes` の中にある次の処理です。

```kotlin
if (node.elementType != ElementType.IMPORT_DIRECTIVE || forbiddenPrefixes.isEmpty()) return
val importPath = (node.psi as KtImportDirective).importPath?.pathStr ?: return
val matched =
    forbiddenPrefixes.firstOrNull { importPath == it || importPath.startsWith("$it.") }
        ?: return
emit(node.startOffset, errorMessage(importPath, matched), false)
```

import のノードだけを調べ、設定に一致したら `emit` で違反を報告します。`emit` の最後の引数は、自動修正できるかどうかです。WebView を何に置き換えるかは設計上の判断が必要なので、`false` にしています。

クラス全体では `RuleAutocorrectApproveHandler` も実装しています。コールバックの型や import を含む全体は、上のソースへのリンクから確認できます。

## RuleSetProviderV3 とサービスファイルで登録する

ルールを作ったら、ktlint が読み込めるように ruleset へ登録します。[LifeConsoleRuleSetProvider.kt](https://github.com/kokoichi206/life-console/blob/9854380f51c2a209c28d758d5b5baf658ddc2e37/clients/android/lint-rules/src/main/kotlin/dev/kokoichi/lifeconsole/lintrules/LifeConsoleRuleSetProvider.kt) の実装は次の形です。

```kotlin
class LifeConsoleRuleSetProvider : RuleSetProviderV3(RuleSetId("life-console")) {
    override fun getRuleProviders(): Set<RuleProvider> =
        setOf(
            RuleProvider { NoErrorMessageStringMatchingRule() },
            RuleProvider { NoForbiddenImportRule() },
        )
}
```

このリポジトリには別のルールもあるため、`setOf` に 2 つ並んでいます。今回の禁止 import は `NoForbiddenImportRule` です。

もう 1 つ必要なのが、次のサービスファイルです。

```text
lint-rules/src/main/resources/META-INF/services/com.pinterest.ktlint.cli.ruleset.core.api.RuleSetProviderV3
```

中身には Provider の完全修飾クラス名を 1 行で書きます。

```text
dev.kokoichi.lifeconsole.lintrules.LifeConsoleRuleSetProvider
```

クラスを定義するだけでなく、このファイルを JAR に含めて `ServiceLoader` から見つけられるようにします。登録方法は [ktlint 1.8.0 のカスタムルールのドキュメント](https://ktlint.github.io/ktlint/1.8.0/api/custom-rule-set/)に沿っています。

## Gradle から ruleset を読み込む

`settings.gradle.kts` に `include(":lint-rules")` を追加し、ルールを Kotlin/JVM の独立したモジュールにします。

[lint-rules/build.gradle.kts](https://github.com/kokoichi206/life-console/blob/9854380f51c2a209c28d758d5b5baf658ddc2e37/clients/android/lint-rules/build.gradle.kts) では、ktlint の API を `compileOnly` で参照しています。実行側と API のバージョンをそろえ、ruleset の JAR に同梱しないためです。

```kotlin
dependencies {
    compileOnly(libs.ktlint.rule.engine.core)
    compileOnly(libs.ktlint.cli.ruleset.core)
    testImplementation(libs.ktlint.rule.engine.core)
    testImplementation(libs.ktlint.test)
    testImplementation("org.junit.jupiter:junit-jupiter:5.11.4")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher:1.11.4")
    testRuntimeOnly("org.slf4j:slf4j-simple:2.0.16")
}
```

`libs.ktlint.*` は [バージョンカタログ](https://github.com/kokoichi206/life-console/blob/9854380f51c2a209c28d758d5b5baf658ddc2e37/clients/android/gradle/libs.versions.toml)の定義です。`ktlint-rule-engine-core`、`ktlint-cli-ruleset-core`、`ktlint-test` をすべて `1.8.0` にそろえています。

[ルートの build.gradle.kts](https://github.com/kokoichi206/life-console/blob/9854380f51c2a209c28d758d5b5baf658ddc2e37/clients/android/build.gradle.kts) では、各プロジェクトに ktlint-gradle を適用し、実行する ktlint のバージョンも同じカタログから渡します。

```kotlin
val ktlintVersion = libs.versions.ktlint.get()

allprojects {
    apply(plugin = "org.jlleitschuh.gradle.ktlint")
    extensions.configure<org.jlleitschuh.gradle.ktlint.KtlintExtension> {
        version.set(ktlintVersion)
        filter {
            exclude("**/build/**")
        }
    }
}
```

最後に、検査するモジュールの `ktlintRuleset` に依存を追加します。

```kotlin
subprojects {
    if (path != ":lint-rules") {
        dependencies.add("ktlintRuleset", project(":lint-rules"))
    }
}
```

`:lint-rules` 自身は除外します。ここにも自作 ruleset を読み込ませると、自分自身への依存になります。

`ktlintRuleset` にプロジェクト依存を追加する方法は、[ktlint-gradle 14.0.1 の README](https://github.com/JLLeitschuh/ktlint-gradle/tree/v14.0.1#custom-rules)でも案内されています。

## 検出する例・しない例をテストする

[NoForbiddenImportRuleTest.kt](https://github.com/kokoichi206/life-console/blob/9854380f51c2a209c28d758d5b5baf658ddc2e37/clients/android/lint-rules/src/test/kotlin/dev/kokoichi/lifeconsole/lintrules/NoForbiddenImportRuleTest.kt) では、`ktlint-test` の `assertThatRule` を使っています。

例えば、完全一致の import を検出するテストです。

```kotlin
private val ruleAssertThat = assertThatRule { NoForbiddenImportRule() }

@Test
fun rejectsExactImportMatch() {
    ruleAssertThat("import android.webkit.WebView\n")
        .withEditorConfigOverride(
            FORBIDDEN_IMPORT_PREFIXES_PROPERTY to "android.webkit.WebView",
        )
        .hasLintViolationWithoutAutoCorrect(
            1,
            1,
            NoForbiddenImportRule.errorMessage(
                "android.webkit.WebView",
                "android.webkit.WebView",
            ),
        )
}
```

先頭の `1, 1` は、違反を報告する行と列です。自動修正をしないことも検証しています。

禁止プレフィックスを `android.webkit` としたときの境界もテストしました。

| コード・設定 | 結果 |
| --- | --- |
| `import android.webkit.WebView` | 検出する |
| `import android.webkit.WebView as Browser` | 検出する |
| `import android.webkit.*` | 検出する |
| `import android.webkitextra.SomeClass` | 検出しない |
| 禁止リストを未設定にする | 検出しない |
| ルール ID を指定してファイル単位で抑制する | 検出しない |

検出したいコードだけでなく、通してよいコードを含めて 9 ケースです。実装変更でパッケージ境界の条件を落としたら、非検出側のテストで気付けます。

## ローカルと GitHub Actions で実行する

`clients/android/` で、次のコマンドを実行します。

```bash
./gradlew ktlintCheck :lint-rules:test --no-daemon
```

`ktlintCheck` はアプリのソースを検査し、`:lint-rules:test` は自作ルールのテストを実行します。

記事を書く際にも、公開コードを別のフォルダへ取り出してこのコマンドを実行しました。禁止 import の 9 ケースと、もう一方のルールの 11 ケースが通りました。

さらにアプリのソースに `import android.webkit.WebView` とその型を使うコードを追加すると、`:app:ktlintMainSourceSetCheck` が失敗しました。違反コードを取り除き、`--rerun-tasks` を付けて再実行すると成功します。ルール単体のテストに加えて、Gradle から読み込まれるところまで確認できました。

GitHub Actions でも、JDK 17 と Android SDK を準備した後に同じコマンドを実行します。

```yaml
- name: Run Kotlin lint and custom rule tests
  run: ./gradlew ktlintCheck :lint-rules:test --no-daemon
```

[実際の workflow](https://github.com/kokoichi206/life-console/blob/9854380f51c2a209c28d758d5b5baf658ddc2e37/.github/workflows/ci-android.yml)では、`working-directory` を `clients/android` に設定しています。Android Lint やビルドは別のステップで実行しています。

## このルールで検出できる範囲

検査しているのは import の構文です。<br>
例えば `android.webkit.WebView` とコード中に完全修飾名で書き、import を使わなければ、このルールでは検出できません。<br>
型解決を伴う利用箇所の検査まではしていません。

また、プロパティ未設定のファイルは検査対象外で、`@file:Suppress("ktlint:life-console:no-forbidden-import")` による抑制もできます。今回の例でも、feature 層で直接例外型を参照する経路をすべて塞げるわけではありません。

以前書いた [CLAUDE.md の規約を ESLint カスタムルールにする記事](https://koko206.hatenablog.com/entry/2026/07/08/173341)と同じく、今回も構文で判断できる部分を lint に任せました。レビューでは、lint が見ていない完全修飾名での参照や、例外を認める理由を確認します。
