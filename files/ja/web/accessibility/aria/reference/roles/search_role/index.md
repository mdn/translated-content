---
title: "ARIA: search ロール"
short-title: search
slug: Web/Accessibility/ARIA/Reference/Roles/search_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`search` ロールは、ページ、サイト、サイトの集まりを検索するためのページのセクションを識別します。

```html
<form role="search">
  <!-- 検索入力 -->
</form>
```

## 説明

`search` ロールは[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)で、文書やアプリケーションの検索機能を構成するすべての要素を囲むコンテナー要素に追加できます。子孫要素には [`<input type="search">`](/ja/docs/Web/HTML/Reference/Elements/input/search) を含めることができます。文書に複数の検索がある場合は、それぞれに固有のラベルを付けてください。同じ検索を繰り返す場合は、同じラベルを使用します。[`<input>` 要素の `search` 型](/ja/docs/Web/HTML/Reference/Elements/input/search)がありますが、これだけでは検索ランドマークを定義しません。検索ランドマークを定義するには、{{HTMLElement("search")}} 要素を使用してください。

## アクセシビリティの注意事項

[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)は、文書の大きな全体的なセクションを識別するために控えめに使用することを意図しています。ランドマークロールを多く使うと、スクリーンリーダーで「ノイズ」が発生し、ページ全体のレイアウトを理解しにくくなることがあります。

## ベストプラクティス

### HTML を推奨

{{HTMLElement("search")}} 要素を使用すると、その要素が `search` ロールを持つことがブラウザーから自動的に伝えられます。可能であれば、`search` ロールの代わりに意味を持つ `<search>` 要素を使用してください。

`search` 型の `<input>` がすでに {{HTMLElement("form")}} 内に含まれている場合は、フォームを別の `<search>` 要素で囲む必要がないかもしれません。この場合、`<form>` 自体に `role="search"` を使用してもかまいません。

### ランドマークのラベル付け

#### 複数のランドマーク

文書内に複数の `search` ランドマークロールがある場合は、それぞれのランドマークにラベルを付けます。このラベルにより、支援技術のユーザーはそれぞれのランドマークの目的を素早く理解できます。

```html
<form id="site-search" role="search" aria-label="サイト全体">
  <!-- 検索入力 -->
</form>

…

<form id="page-search" role="search" aria-label="このページ">
  <!-- 検索入力 -->
</form>
```

#### 繰り返されるランドマーク

文書内で `search` ランドマークロールが繰り返され、両方のランドマークのコンテンツが同じ場合は、それぞれに同じラベルを使用してください。例えば、ページの上部と下部でサイト全体の検索を繰り返す場合です。

```html
<header>
  <form id="site-search-top" role="search" aria-label="サイト全体">
    <!-- 検索入力 -->
  </form>
</header>

…

<footer>
  <form id="site-search-bottom" role="search" aria-label="サイト全体">
    <!-- 検索入力 -->
  </form>
</footer>
```

#### 冗長な説明

スクリーンリーダーは、ランドマークロールの種類を読み上げます。このため、ラベルでランドマークが何であるかを説明する必要はありません。例えば、検索ロール (`role="search"`) の宣言で [`aria-label="サイト全体の検索"`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) と設定すると、「サイト全体の検索検索」と重複して読み上げられることがあります。

## 例

{{HTMLElement("form")}} が検索フォームの場合、[`form`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/form_role) ロールの代わりに `search` ロールを使用してください。

```html
<form id="search" role="search">
  <label for="search-input">このサイトを検索</label>
  <input type="search" id="search-input" name="search" spellcheck="false" />
  <input value="検索" type="submit" />
</form>
```

## 仕様書

{{Specifications}}

## 関連情報

- {{HTMLElement('form')}} 要素
- {{HTMLElement('input')}} 要素
- {{HTMLElement('search')}} 要素
- [`<input type="search">`](/ja/docs/Web/HTML/Reference/Elements/input/search)
- [HTML のセクションとアウトラインの使用](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)
