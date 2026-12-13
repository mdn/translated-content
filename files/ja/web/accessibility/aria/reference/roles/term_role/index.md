---
title: "ARIA: term ロール"
short-title: term
slug: Web/Accessibility/ARIA/Reference/Roles/term_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`term` ロールは、オプションで対応する [`definition`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/definition_role) を持つ単語やフレーズに使用することができます。

## 解説

`term` ロールは、オプションで対応する [`definition`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/definition_role) を持つ単語やフレーズに使用できます。HTML の {{HTMLElement("dfn")}} 要素や、定義リスト ({{HTMLElement("dl")}}) 内の定義項 ({{HTMLElement("dt")}}) 要素と意味が同じです。

`term` ロールは、作成者によって定義が提供された、またはユーザーによって提供されることが期待されている単語または語句を明示的に識別するために使用します。既存の定義、または定義を入力するフォームやフォームコントロールがある場合、作者は [`aria-details`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-details) を設定し、関連の要素を指すようにすべきです (SHOULD)。

`role="term"` をリンクのような対話的要素に使用しないでください。支援技術ユーザーが要素と対話するのを妨害する可能性があるからです。また、用語そのものがアクセシビリティ名なので、 [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) や [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) は使用しないでください。

> [!WARNING]
> アクセシブル名は用語そのものでなければなりませんので、`aria-label` や `aria-labelledby` は使用しないでください。

### 関連付けられる WAI-ARIA ロール、ステート、プロパティ

なし。

### キーボード操作

なし。

### 必要な JavaScript 機能

なし。

## アクセシビリティの注意事項

`role="term"` をリンクなどの対話的な要素に使用しないでください。支援技術のユーザーが要素と対話するのを妨げる可能性があります。

## ベストプラクティス

用語自体でアクセシブル名を定義できるようにしてください。`aria-label` や `aria-labelledby` は使用しないでください。

## 例

```html
<p>
  <span role="term">マンスプレイニング</span>とは、
  <span role="definition"
    >「man」と「explaining」を組み合わせた造語で、すでにその話題について詳しい人に、尋ねられてもいないのに説明する上から目線の行為を指します。多くの場合、すでに誰かが説明した後に行われます。</span
  >
</p>
```

意味をより明確にするため、上記は次のようにも書けます。

```html
<p>
  <dfn role="term">マンスプレイニング</dfn>とは、
  <span role="definition"
    >"man" と "explain"
    を組み合わせた造語で、すでにその話題について詳しい人に、尋ねられてもいないのに説明する上から目線の行為を指します。
    多くの場合、すでに誰かが説明した後に行われます。</span
  >
</p>
```

または ARIA なしで書くとこうなります（ただし、表示したいように表示されない可能性があります）。

```html
<dl>
  <dt>マンスプレイニング</dt>
  <dd>
    "man" と "explain"
    を組み合わせた造語で、すでにその話題について詳しい人に、尋ねられてもいないのに説明する上から目線の行為を指します。多くの場合、すでに誰かが説明した後に行われます。
  </dd>
</dl>
```

## 仕様書

{{Specifications}}

## 関連情報

- [ARIA: `definition` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/definition_role).
- HTML の {{HTMLElement('dfn')}} 要素
