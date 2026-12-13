---
title: "ARIA: feed ロール"
short-title: feed
slug: Web/Accessibility/ARIA/Reference/Roles/feed_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`feed` は、動的にスクロールできる `article` の `list` で、ユーザーがスクロールするとリストの先頭または末尾に記事が追加または削除されます。`feed` を使うと、スクリーンリーダーは閲覧モードの読み取りカーソルを使って、リッチコンテンツのストリームを読みながらスクロールできます。ユーザーが読むにつれてコンテンツが追加で読み込まれるため、このストリームは無限にスクロールできる場合があります。

```html
<section role="feed" aria-busy="false">
  …
  <article aria-posinset="427" aria-setsize="-1">…</article>
  <article aria-posinset="428" aria-setsize="-1">…</article>
  <article aria-posinset="429" aria-setsize="-1">…</article>
  …
</section>
```

## 解説

`feed` は [`list`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/list_role) の一種で、スクロール可能な [`article`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/article_role) を含むコンテナーロールです。スクロールすると、リストの先頭または末尾に記事が追加される場合があります。このロールを使うと、支援技術は閲覧モードの読み取りカーソルを使って、リッチコンテンツのストリームを読みながらスクロールできます。RSS フィード、ニュースフィード、Facebook、Instagram、Mastodon などのソーシャルメディアフィード、e コマースページ上の関連商品のリストなどが例です。これらのストリームは有限の場合も無限の場合もあり、ユーザーがスクロールするにつれてコンテンツが追加で読み込まれます。`feed` パターンを実装すると、スクリーンリーダーは読み取りモードでフィード内のコンテンツを確実に読み取り、その読み込みを開始できます。

静的な HTML 要素を表す文書構造要素とは異なり、`feed` ロールには特定の操作とキーボードナビゲーションの実装が必要です。`feed` は、子要素が {{HTMLElement('article')}} であるか、`article` ロールを持つコンテナー要素です。`feed` 内の各記事は、`tabindex` を `0` または `-1` にしてフォーカス可能にしてください。記事またはその子孫要素がフォーカスを受け取ったときは、記事が画面内に表示されるようスクロールしてください。記事の追加がブラウザーのメインスレッドを占有する場合は、`feed` 自体の `aria-busy` を `true` に設定し、処理が終わったら必ず `false` に戻してください。そうしないと、ユーザーに更新が表示されない場合があります。

記事数がわかっている場合は、記事自体に [`aria-setsize`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-setsize) を設定してください。ただし、総数がとても大きい、不定、または頻繁に変化する場合は、フィードのサイズが不明であることを示すため、`aria-setsize="-1"` を設定してください。

フィードパターンのもう 1 つの特徴は、斜め読みです。フィード内の記事には、[`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) によるアクセシブルネームと `aria-describedby` による説明の両方を設定できます。これにより、記事ごとに移動するとき、ラベルの後にどの要素を読み上げるかをスクリーンリーダーに示せます。記事のタイトルと主要コンテンツを提供する要素を特定すると、支援技術はユーザーが記事から記事へ移動し、読みたい記事を効率よく見分ける機能を提供できます。

`feed` パターンは、ウェブページと支援技術との間に次の相互運用性に関する合意を確立し、支援技術の読み取りモードで信頼性の高い操作を実現します。

`feed` 内では、ウェブページのコードが次を担います。

- DOM フォーカスを持つ記事に応じて、コンテンツを適切に視覚的にスクロールする。
- DOM フォーカスを持つ記事に応じて、フィード内の記事を読み込む、または削除する。

### キーボード操作

フォーカスが `feed` 内にある場合は、次のようなインターフェイス、または同様のインターフェイスをサポートすることをお勧めします。

- <kbd>Page Down</kbd>: 次の記事にフォーカスを移動します。
- <kbd>Page Up</kbd>: 前の記事にフォーカスを移動します。
- <kbd>Control + End</kbd>: `feed` の後にある最初のフォーカス可能な要素にフォーカスを移動します。
- <kbd>Control + Home</kbd>: `feed` の前にある最初のフォーカス可能な要素にフォーカスを移動します。

ブログ投稿の `feed` 内にコメント用の `feed` がある場合のように、`feed` が別の `feed` 内に入れ子になっている場合、慣例として、<kbd>Tab</kbd> キーで内側の `feed` に移動し、「外側の」記事からその記事内の `feed` の最初の項目に移動するための <kbd>Alt + Page Down</kbd> のようなキーも用意します。内側の `feed` とメインの `feed` の間は、<kbd>Control + End</kbd> を使って移動し、内側の `feed` から外側の `feed` の次の記事にフォーカスを移動します。

### <abbr title="Accessible Rich Internet Applications">WAI-ARIA</abbr> のロール、ステート、プロパティ

- [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label)
  - : `feed` に目に見えるタイトルがない場合、`aria-label` で `feed` 要素のラベルを指定します。ある場合は `aria-labelledby` を参照してください。
- [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)
  - : `feed` に目に見えるタイトルがある場合、タイトルを含む要素を参照する `aria-labelledby` を `feed` 要素に設定します。ない場合は `aria-label` を追加してください。
- [`aria-busy`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-busy)
  - : 記事を `feed` に追加または削除しているときなど、処理中は更新操作の間 `aria-busy="true"` を設定します。操作が完了したら `false` に戻してください。そうしないと、変更が表示されない場合があります。
- `article`
  - : `feed` 内のコンテンツの各セクションは、`<article>` 要素または [`article`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/article_role) ロールを持つ要素に含めてください。各 `article` には、記事のタイトル、または識別ラベルとして機能するほかの子要素を参照する `aria-labelledby` を設定してください。各記事には、記事の主要コンテンツとして機能する記事内の 1 つ以上の要素を参照する `aria-describedby` を設定することが望ましいです。各 `article` 要素では、フィード内の位置を示す値を [`aria-posinset`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-posinset) に設定します。また、[`aria-setsize`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-setsize) には、読み込み済みの記事の総数またはフィード内の記事の総数のうち、ユーザーにとってより役立つ方を設定します。フィード内の総数がわからない場合は、`aria-setsize="-1"` を設定してください。

### 必要な JavaScript 機能

特定の機能はありません。ただし、属性が必要とする処理は実装してください。たとえば、必要に応じて更新操作中に [`aria-busy`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-busy) を `true` に設定し、完了時に `false` に戻します。

注: 上記のキーボード操作を実装する責任は作成者にあります。

## ベストプラクティス

優れたユーザーエクスペリエンスを確保するため、`feed` の途中で記事を挿入または削除することは避けてください。ユーザーが `feed` の末尾に到達する前に新しい記事を読み込み、キーボードを使うユーザーが `feed` 内を移動できるよう、記事間でフォーカスを移動するキーボード操作を用意してください。[キーボード操作](#キーボード操作)を参照してください。

## 例

[フィードパターンの実装例](https://www.w3.org/WAI/ARIA/apg/patterns/feed/examples/feed/)<sup>(英語)</sup>

## 仕様書

{{Specifications}}

## 関連情報

- HTML の {{HTMLElement('article')}} 要素
- HTML の {{HTMLElement('ul')}} 要素（順序なしリスト）
- [`article`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/article_role)
- [`list`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/list_role)
