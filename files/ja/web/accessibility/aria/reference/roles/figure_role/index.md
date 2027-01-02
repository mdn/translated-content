---
title: "ARIA: figure ロール"
short-title: figure
slug: Web/Accessibility/ARIA/Reference/Roles/figure_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

ARIA の `figure` ロールは、適切な意味を持つ要素が存在しないページコンテンツ内の図表を識別するために使用できます。図表は一般に、通常の文章の流れとは異なる方法で情報を伝える、1 つ以上の画像、コードスニペット、その他のコンテンツで構成されます。

## 解説

`figure` は、知覚可能なコンテンツのセクションで、通常はグラフィック文書、画像、コードスニペット、例示テキストを含みます。図表の各部分は、ユーザーがナビゲートできる場合があります。ひとまとまりの図表として扱うコンテンツ（画像、動画、音声、コードスニペット、その他のコンテンツを含む場合があります）は、`role="figure"` を使って図表として識別できます。

```html
<div role="figure" aria-labelledby="caption">
  <img src="image.png" alt="ここに画像の説明を記述します" />
  <p id="caption">図表 1: キャプション</p>
</div>
```

上記の例では、画像とキャプションという 2 つの別々のコンテンツ項目で図表を構成しています。これらを、`role="figure"` を使ってコンテンツを図表として識別する {{htmlelement("div")}} 要素で囲んでいます。

HTML では、{{HTMLElement('figure')}} 要素と {{HTMLElement('figcaption')}} 要素を使ってください。`figcaption` は図表のアクセシブルネームになります。HTML を使わない場合や古い HTML を改修する場合は、図表のキャプションを参照する [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) を図表に設定してください。目に見えるキャプションがない場合は、[`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) を使えます。

```html
<div role="figure" aria-labelledby="figure-1">
  …
  <p id="figure-1">図表を説明するテキスト。</p>
</div>
```

- テキストが簡潔なラベルの場合は、`aria-labelledby` を使ってください。
- テキストが長い説明の場合は、[`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) を使ってください。
- 目に見える図表のキャプションがない場合は、[`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) を使ってください。

これらは ARIA を使わず、HTML の {{HTMLElement('figure')}} 要素と {{HTMLElement('figcaption')}} 要素を使って意味的にマークアップすることもできます。

```html
<figure>
  <img src="image.png" alt="ここに画像の説明を記述します" />
  <figcaption>図表 1: キャプション</figcaption>
</figure>
```

> [!NOTE]
> 可能であれば、適切な意味を持つ HTML 要素（{{HTMLElement("figure")}} と {{HTMLElement("figcaption")}}）を使って図表とキャプションをマークアップしてください。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby)
  - : キャプションとして機能する参照テキストを含む要素の `id`。
- [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)
  - : ラベルとして機能するテキストを含む要素の `id`。
- [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label)
  - : ラベルとして使えるテキストを含む要素がない場合、`figure` ロールを持つ要素または `<figure>` 要素の `aria-label` 値に、ラベルを直接指定できます。

### キーボード操作

このロールに固有のキーボード操作はありません。

### 必要な JavaScript 機能

このロール固有の JavaScript 要件はありません。HTML の意味付けを制御できない場合は、JavaScript でロールやプロパティを追加することで、HTML のアクセシビリティを向上させられます。

## ベストプラクティス

必要な場合に限り `role="figure"` を使ってください。たとえば、HTML を制御できないものの、JavaScript を使って後から動的にアクセシビリティを向上できる場合です。

可能であれば、適切な意味を持つ HTML 要素（{{htmlelement("figure")}} と {{htmlelement("figcaption")}}）を使って図表とキャプションをマークアップしてください。たとえば、上記の例は次のように書き直せます。

```html
<figure>
  <img
    src="diagram.png"
    alt="素晴らしい 4 つの層と相対的な優先順位を示す図 —
         音楽、猫、自然、アイスクリーム" />
  <pre>
`
    let awesome = ['音楽', '猫', '自然', 'アイスクリーム'];
`</pre>
  <figcaption>図表 1: 素晴らしい 4 つの層。</figcaption>
</figure>
```

## 例

ページの最初の例を拡張し、`aria-labelledby` で ID を参照することで、図表の説明的なラベルを提供する段落も特定できます。

```html
<div role="figure" aria-labelledby="figure-1">
  <img
    src="diagram.png"
    alt="素晴らしい 4 つの層と相対的な優先順位を示す図 —
        音楽、猫、自然、アイスクリーム" />
  <pre>
`
        let awesome = ['音楽', '猫', '自然', 'アイスクリーム'];
      `</pre>
  <p id="figure-1">図表 1: 素晴らしい 4 つの層。</p>
</div>
```

## 仕様書

{{Specifications}}

## 関連情報

- [Accessibility Object Model](https://wicg.github.io/aom/spec/)<sup>(英語)</sup>
- [ARIA in HTML](https://w3c.github.io/html-aria/)<sup>(英語)</sup>
- [HTML の `<figure>` 要素](/ja/docs/Web/HTML/Reference/Elements/figure)
- [HTML の `<figcaption>` 要素](/ja/docs/Web/HTML/Reference/Elements/figcaption)
