---
title: "ARIA: article ロール"
short-title: article
slug: Web/Accessibility/ARIA/Reference/Roles/article_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`article` ロールは、ページ、文書、またはウェブサイト内で、それ自体で完結できるセクションを示します。通常は、コメント、フォーラム投稿、新聞記事など、1 ページにまとめられた関連コンテンツに設定します。

```html
<div role="article">
  <h2>この区間の見出し</h2>
  <p>この区間の段落。</p>
  <p>別の段落。</p>
  ... 記事を操作したり共有したりするためのコントロール ...
</div>
<div role="article">...</div>
```

この例では、同じような構造を持ち、互いに関連する 2 つの記事を 1 ページに並べて表示しています。

> [!NOTE]
> `article` ロールを持つ `<div>` ではなく、{{HTMLElement('article')}} 要素を使用してください。**利用できる場合は、常にネイティブの要素を使用してください。**

`role="article"` を使用せず、代わりに `<article>` 要素を使用してください。

```html
<article>
  <h2>この区間の見出し</h2>
  <p>この区間の段落。</p>
  <p>別の段落。</p>
  ... 記事を操作したり共有したりするためのコントロール ...
</article>
<article>...</article>
```

## 解説

`article` [文書構造ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#1._文書構造ロール)は、文書、ページ、またはサイト内のセクションを表します。そのセクションだけで独立していれば、完全な文書、ページ、またはサイトとして見ることができます。複数の記事セクションをまとめる目的は、それらの関係を示すことです。

記事はナビゲーションランドマークとは見なされませんが、ランドマークに対応する多くの支援技術は、記事間を移動する手段も提供します。また、記事内のネスト関係を表示することもあります。

記事はネストできます。ネストされた記事は、それを含む記事に直接関連しますが、ネスト階層の外側にある記事とは必ずしも関連しません。具体的な使用例については、例を参照してください。

記事がフィードの一部である場合、[`aria-posinset`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-posinset) 属性と [`aria-setsize`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-setsize) 属性を設定して、その記事がフィード内のどの位置にあるかを示すことができます。

スクリーンリーダーやその他の支援技術がパススルーモードになる `application` ロールやその他のウィジェット内では、記事を使用して、囲まれたコンテンツを通常のウェブコンテンツとして扱うように切り替えるべきであることを示せます。

意味的な情報を持たない要素に `article` ロールを指定するのではなく、{{HTMLElement('article')}} 要素を使用してください。ユーザーエージェントは、この要素を `article` ロールと同様に適切なアクセシビリティ情報へ変換します。{{HTMLElement('article')}} 要素を使用すると、検索エンジンがページ構造をより適切に把握するのにも役立ちます。`role="article"`、またはできれば `<article>` の適切な使用例には、ブログ投稿、フォーラム投稿、フォーラムやブログ投稿へのコメント、ソーシャルメディアフィード内の項目などがあります。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`aria-posinset`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-posinset)
  - : フィード内で、1 から始まる番号に基づいて、この記事の位置を示します。
- [`aria-setsize`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-setsize)
  - : フィード内の記事の総数を示します。

### キーボード操作

このロールは、特定のキーボード操作に対応していません。

### 必要な JavaScript 機能

- イベントハンドラー
  - : このロールにイベントハンドラーは必要ありません。
- 属性値の変更
  - : フィードを作成するときは、各 `article` ロールに適切な値の `aria-posinset` 属性と `aria-setsize` 属性を設定してください。`aria-posinset` の値は 1 から始まります。

> [!NOTE]
> **利用できる場合は、常にネイティブの要素を使用してください。** `article` ロールを持つ `<div>` ではなく、{{HTMLElement('article')}} 要素を使用してください。

## 優先順位

このロールは HTML の {{HTMLElement('article')}} 要素に対応するため、可能であればその要素を使用してください。このロールの子要素に特定のロールを指定する必要はありません。[`feed`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/feed_role) ロールを持つ要素の直接の子として許可されるロールは、これだけです。

## 例

- WAI-ARIA 1.1 のオーサリングプラクティスにあるフィードデザインパターンの[レストラン推薦フィードの表示例](https://www.w3.org/WAI/ARIA/apg/patterns/feed/examples/feed-display.html)と、別ページの[解説](https://www.w3.org/WAI/ARIA/apg/patterns/feed/examples/feed/)

## 仕様書

{{Specifications}}

## 関連情報

- [`feed` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/feed_role)
- [`section` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/section_role)
- {{HTMLElement('article')}} 要素
- {{Glossary("RSS")}}
