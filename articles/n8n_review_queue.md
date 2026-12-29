# GitHub の PR 10 件を n8n で仕分けたら朝の通知が 0 件になった

AI エージェントに作業を頼むようになって、PR を出すところまで任せる機会が増えました。

GitHub を開くと緑のチェックがずらっと並んでいます。で、今やることはどれだっけ。

試しにこのブログの PR を n8n に渡してみたら、開いていた 10 件のうち、朝いちで通知したいものは 0 件でした。でも、後でちゃんと読みたい PR は 9 件あります。

※ この記事には XServer VPS クラウドの広告が含まれます。

<!-- more -->

## CI が通った PR を集めると 9 件残った

[このブログのリポジトリ](https://github.com/kokoichi206/hatena-blog/pulls)で、2026 年 12 月 27 日の夜に開いていた PR は 10 件。下書き 1 件を除いた 9 件すべてで CI が通っていました。

どれも自分が出した PR で、誰にもレビューを依頼していません。記事を読んで公開するか決める作業は残っています。ただ、毎朝同じ 9 件が届くと、そこに 1 件だけ修正依頼が混ざっても見落としそうです。

自分宛てのレビュー依頼を見るだけなら、GitHub の検索欄にこれを入れれば済みます。

```text
is:open is:pr draft:false user-review-requested:@me
```

今回は、自分が出した PR のうち、修正が必要なものも一緒に拾いたい。そこで n8n で、朝に通知するものと、時間が取れたときに開く一覧を分けました。

| 分類 | 拾う条件 | 朝の通知 |
| --- | --- | --- |
| 修正する（`fix`） | 自分の PR に変更要求があるか、チェックが失敗している | する |
| レビューする（`review`） | 自分宛てのレビュー依頼があり、チェックが成功している | する |
| 後で読む（`check`） | 自分の PR でチェックが成功し、レビュー依頼が残っていない | しない |

下書きは最初に除きます。変更要求があれば、チェックが成功していても「修正する」を優先します。

## 同じ緑のチェックで行き先が変わる

手元の PR だけだと、肝心の通知が出るパターンを試せません。架空の PR を 8 件作って、同じ処理に通しました。

| PR | 状態 | 結果 |
| --- | --- | --- |
| #1 | 自分の下書き。CI 成功 | 対象外 |
| #2 | 自分の PR。CI 失敗 | 修正する |
| #3 | 自分の PR。CI 成功。変更要求あり | 修正する |
| #4 | 自分にレビュー依頼。CI 成功 | レビューする |
| #5 | 自分にレビュー依頼。CI 実行中 | 保留 |
| #6 | 自分の PR。別の人にレビュー依頼中。CI 成功 | 保留 |
| #7 | 自分の PR。チェックなし | 保留 |
| #8 | 自分の PR。レビュー依頼なし。CI 成功 | 後で読む |

最初に間違えそうだったのは #6 です。「自分にレビュー依頼が来ていない」という条件だと、他の人のレビューを待っている PR まで「後で読む」に入ります。

ここは依頼先に自分がいるかと、依頼が何件残っているかを別々に見ます。たとえば #8 で誰かに再レビューを頼んだら、次の実行では #6 と同じ扱いになります。

## n8n で試す

[Docker で起動した n8n](https://docs.n8n.io/hosting/installation/docker/) のバージョンは 2.50.20 です。まずは通知先をつながず、次の 4 つのノードを順につなぎます。

```text
Manual Trigger → Code（入力）→ Code（仕分け）→ If（通知する？）
```

### GitHub から 1 回だけ取得する

毎回同じデータで試せるように、[GitHub CLI](https://cli.github.com/manual/gh_api) で取得した結果を使い回しました。

次の内容を `prs.graphql` に保存します。`owner` と `name` は調べたいリポジトリに合わせてください。

```graphql
{
  viewer { login }
  repository(owner: "kokoichi206", name: "hatena-blog") {
    pullRequests(states: OPEN, first: 50, orderBy: {field: UPDATED_AT, direction: DESC}) {
      nodes {
        number title url isDraft reviewDecision
        author { login }
        reviewRequests(first: 20) {
          totalCount
          nodes { requestedReviewer { ... on User { login } } }
        }
        commits(last: 1) {
          nodes { commit { statusCheckRollup { state } } }
        }
      }
    }
  }
}
```

GitHub CLI にログインした状態で実行します。

```sh
gh api graphql -F query=@prs.graphql > result.json
```

最初の Code ノードで JavaScript を選び、次の `{}` を `result.json` の中身で置き換えます。実データがワークフローに残るので、共有用には架空のデータを使ってください。

```js
const response = {};
return [{ json: response }];
```

### 自分が次にやることを振り分ける

2 つ目の Code ノードも JavaScript で、モードは「Run Once for All Items」です。

```js
const { data, errors } = $input.first().json;
if (errors?.length) throw new Error(errors[0].message);

const me = data.viewer.login;
const queue = { fix: [], review: [], check: [] };
for (const pr of data.repository.pullRequests.nodes) {
  if (pr.isDraft) continue;
  const mine = pr.author?.login === me;
  const state = pr.commits.nodes[0].commit.statusCheckRollup?.state;
  const requested = pr.reviewRequests.nodes.some(
    r => r.requestedReviewer?.login === me
  );
  const label = '#' + pr.number + ' ' + pr.title + ' ' + pr.url;
  if (mine && (pr.reviewDecision === 'CHANGES_REQUESTED' ||
      state === 'FAILURE' || state === 'ERROR')) {
    queue.fix.push(label);
  } else if (state === 'SUCCESS') {
    if (requested) queue.review.push(label);
    if (mine && pr.reviewRequests.totalCount === 0) queue.check.push(label);
  }
}
return [{ json: queue }];
```

`viewer.login` は GitHub CLI でログインしているユーザーです。保存した JSON を使っている間は、実行する人が変わっても判定の基準はこのユーザーです。

今回は更新順の 50 件まで、各 PR のレビュー依頼は先頭の 20 件までを調べます。チーム宛ての依頼は個人宛てに含めません。チェックがない場合も成功とは扱いません。

また、`check` はあくまで自分で読む候補です。レビューの承認やマージできるかどうかは、別途 GitHub で確認します。

### 通知がない日はここで止める

[If ノード](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.if/)の条件を「Number」→「is greater than」にして、左辺に以下の式、右辺に `0` を入れます。

```text
{{ $json.fix.length + $json.review.length }}
```

ここで注意したいのが、仕分けの結果は常に **1 アイテム** という点です。アイテム数で判定すると通知がない日も通ってしまいます。

実行結果はこうなりました。

| 入力 | 修正する | レビューする | 後で読む | If の出力 |
| --- | --- | --- | --- | --- |
| 架空の PR 8 件 | 2 件 | 1 件 | 1 件 | true |
| ブログの PR 10 件 | 0 件 | 0 件 | 9 件 | false |

`false` の日も、仕分けの出力にある `check` を開けば、後で読む PR のタイトルと URL が残っています。

### 通知先をつなぐ前に試す

「後で読む」に入った PR があれば、入力用の Code ノードで、最後の `return` の直前に次の 2 行を足してみてください。`8` はその PR の番号に置き換えます。

```js
const pr = response.data.repository.pullRequests.nodes.find(p => p.number === 8);
pr.commits.nodes[0].commit.statusCheckRollup.state = 'FAILURE';
```

変更するのは読み込んだデータだけです。GitHub 側の状態は変わりません。もう一度実行すると、その PR だけが「後で読む」から「修正する」に移り、If の true 側に結果が出ます。確認後はこの 2 行を外します。

## 毎朝動かすなら

ここまで試したのは手動実行と分岐までです。次は入力を次のように入れ替えると、毎回 JSON を貼り付けずに済みます。

- Manual Trigger を [Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/) に替えて、タイムゾーンを `Asia/Tokyo`、実行時刻を朝 9 時にする。
- 入力用の Code を [GraphQL ノード](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.graphql/) に替える。`https://api.github.com/graphql` に POST し、リクエストとレスポンスは JSON を選ぶ。Query には先ほどのクエリを入れる。
- Header Auth の認証情報に `Authorization` と `Bearer <トークン>` を設定する。GitHub CLI と同じユーザーで、対象の PR とチェックを読み取れるものを使う。
- If の true 側だけに通知先をつなぐ。通知本文は下の式で修正とレビューの分だけ取り出す。

```text
{{ [...$json.fix, ...$json.review].join('\n') }}
```

あとはワークフローを公開すれば定期実行できます。ただ、朝 9 時に手元の Mac がスリープ中だと、その時刻に n8n を動かせません。

まずは手元で何日か動かして、届いた一覧から実際に PR を開くか試すつもりです。

Mac を開く前に一覧が届いてほしい場合、サーバーの管理を任せるなら [n8n Cloud](https://n8n.io/pricing/) が手軽です。自分で Docker を管理して他の処理も一緒に動かすなら、
<a href="https://px.a8.net/svt/ejp?a8mat=4BJ0PP+9R9ROY+CO4+4ASX02" rel="nofollow">XServer VPS クラウド</a>
<img border="0" width="1" height="1" src="https://www18.a8.net/0.gif?a8mat=4BJ0PP+9R9ROY+CO4+4ASX02" alt="">
が候補です。

XServer VPS クラウドには [Docker のセットアップ手順](https://vpscloud.xserver.ne.jp/support/manual/man_setupscript_docker.php)があります。n8n の更新やデータのバックアップは自分で行います。今回試したのは手元の Docker までで、VPS 上での動作は未確認です。

## おわりに

今回一番よかったのは、朝の通知を 0 件にしても、後で読む 9 件の置き場所があることでした。

ブログの記事をじっくり読むのは夜でもいいけれど、自分が直せば先に進む PR には朝のうちに気づきたい。今のところ、このくらいの分け方がちょうどよさそうです。
