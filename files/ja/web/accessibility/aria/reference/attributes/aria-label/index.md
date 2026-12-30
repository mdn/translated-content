---
title: "ARIA: aria-label 属性"
short-title: aria-label
slug: Web/Accessibility/ARIA/Reference/Attributes/aria-label
l10n:
  sourceCommit: f81599343ec5bd4571b3adaa1c6e4d5ded60b8e1
---

`aria-label` 属性は、要素のロールが[名前付けを禁止していない](#関連するロール)限り、要素に名前を付けるために使用できる文字列値を定義します。

## 解説

要素のデフォルトの{{Glossary("accessible_name", "アクセシブル名")}}がない場合、またはアクセシブル名が要素の内容を正確に記述しておらず、オブジェクトに意味を与えるために DOM 内の関連付け可能なコンテンツがない場合があります。よくある例は、テキストがなく SVG アイコンを含むボタンです。

[禁止ロールの一覧](#関連するロール)に含まれず、アクセシブル名がないか正確でない要素で、 [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) 属性で参照できる DOM 内のコンテンツがない場合、`aria-label` 属性を使用して、設定する対話型要素にラベル付けする文字列を定義できます。これにより要素にアクセシブル名が提供されます。

以下のコードは、`<button>` 要素にアクセシブル名を提供するために `aria-label` 属性を使用する例です。この例のボタンには SVG グラフィックが含まれていてテキストがないため、スクリーンリーダーのユーザーがボタンの機能（この場合は「閉じる」）を理解できるようにするために `aria-label` が必要です。

```html
<button aria-label="Close">
  <svg
    aria-hidden="true"
    focusable="false"
    width="17"
    height="17"
    xmlns="http://www.w3.org/2000/svg">
    <path
      d="m.967 14.217 5.8-5.906-5.765-5.89L3.094.26l5.783 5.888L14.66.26l2.092 2.162-5.766 5.889 5.801 5.906-2.092 2.162-5.818-5.924-5.818 5.924-2.092-2.162Z"
      fill="black" />
  </svg>
</button>
```

```js
document.querySelector("button").addEventListener("click", () => {
  myDialog.close();
});
```

> [!NOTE]
> `aria-label` は、暗黙的または明示的なロールによる名前付けが禁止されていない要素に名前を付けるためのものです。要素に名前を付けるための参照先となる可視ラベルがある場合は、`aria-label` よりも `aria-labelledby` の使用を優先することを強く推奨します。

ほとんどのコンテンツは、直接の親要素のテキストコンテンツからアクセシブル名を生成します。特定の属性や関連要素によってアクセシブル名を作成することもできます。

既定では、ボタンのアクセシブル名は {{HTMLElement('button')}} の開始タグと終了タグの間のコンテンツで、画像のアクセシブル名は [`alt`](/ja/docs/Web/HTML/Reference/Elements/img#alt) 属性の内容で、フォーム入力のアクセシブル名は関連付けられた {{HTMLElement('label')}} 要素の内容です。

これらのオプションが利用できない場合、または既定のアクセシブル名が適切でない場合は、`aria-label` 属性を使用して要素のアクセシブル名を定義します。

> [!NOTE]
> `aria-label` はアクセシブル名を持つことができる任意の要素で使用できますが、実際には対話型要素、[ウィジェット](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#2._ウィジェットロール)、[ランドマーク](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)、画像、iframe でのみ対応しています。

`aria-label` を使用する場合は、[`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) も考慮してください。

- 要素にラベル付けできるテキストが表示されていない場合に `aria-label` を使用できます。要素にラベル付けする可視テキストがある場合は、代わりに `aria-labelledby` を使用してください。
- `aria-label` と `aria-labelledby` の目的は同じです。どちらも要素のアクセシブル名を提供します。参照できる可視名がない場合は、`aria-label` を使用してユーザーが認識できるアクセシブル名を提供します。ラベルテキストが DOM にあり、参照することで適切な使い勝手を得られる場合は、`aria-labelledby` の使用を優先してください。同じ要素に両方を使用しないでください。両方が設定されている場合は、`aria-labelledby` が `aria-label` より優先されます。

`aria-label` を使用する場合は、次の追加ガイドラインにも留意してください。

- `aria-label` 属性は通常の意味的な HTML 要素で使用できます。[ARIA `role`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles) が割り当てられている要素に限定されません。
- `aria-label` を「使いすぎない」でください。これは主に支援技術向けのものです。追加の指示を提供したり UI を明確にしたりするには、`aria-label` ではなく、可視テキストと `aria-describedby` または [`aria-description`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-description) を使用してください。指示はスクリーンリーダーのユーザーだけでなく、すべてのユーザーが利用できるべきです（より望ましくは、UI をより直感的にしましょう）。

  > [!NOTE]
  > `aria-label` の内容は支援技術以外には表示されないため、重要な情報はすべてのユーザーに見えるようにすることを検討してください。

- すべての要素にアクセシブル名を指定できるわけではありません。`aria-label` と `aria-labelledby` は、`code`、`term`、`emphasis` などのインライン構造ロールや、`none` を含むアクセシビリティ API に割り当てられないロールには使用しないでください。`aria-label` 属性は、リンク、動画、フォームコントロール、および[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)や[ウィジェットロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#2._ウィジェットロール)を持つ要素など、DOM に可視ラベルがない場合にアクセシブル名を提供するためのものです。
- {{HTMLElement('iframe')}} に `title` を指定し、{{HTMLElement('img')}} に `alt` 属性を定義し、{{HTMLElement('input')}} に {{HTMLElement('label')}} を関連付ける場合は、`aria-label` は必要ありません。ただし、`aria-label` 属性が存在する場合は、iframe の `title`、画像の `alt`、入力の `<label>` テキストより優先され、その要素のアクセシブル名になります。

## 値

- `<string>`
  - : オブジェクトのアクセシブル名となる文字列。

## 関連するインターフェイス

- {{domxref("Element.ariaLabel")}}
  - : {{domxref("Element")}} インターフェイスの [`ariaLabel`](/ja/docs/Web/API/Element/ariaLabel) プロパティは、`aria-label` 属性の値を反映します。
- {{domxref("ElementInternals.ariaLabel")}}
  - : {{domxref("ElementInternals")}} インターフェイスの [`ariaLabel`](/ja/docs/Web/API/ElementInternals/ariaLabel) プロパティは、`aria-label` 属性の値を反映します。

## 関連するロール

作者がアクセシブル名を提供できないロールを**除く**ほとんどすべてのロールで使用します。

`aria-label` は次のロールでは対応して**いません**。

- [`caption`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`code`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`definition`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`deletion`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`emphasis`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`generic`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/generic_role)
- [`insertion`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`mark`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/mark_role)
- [`paragraph`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`presentation`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/presentation_role) / [`none`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/none_role)
- [`strong`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`subscript`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`suggestion`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/suggestion_role)
- [`superscript`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)
- [`term`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/term_role)
- [`time`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/structural_roles)

## 仕様書

{{Specifications}}

## 関連情報

- {{HTMLElement('label')}} 要素
- [`aria-description`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-description)
- [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)
- [Using HTML landmark roles to improve accessibility](/ja/blog/aria-accessibility-html-landmark-roles/) (MDN blog, 2023)
