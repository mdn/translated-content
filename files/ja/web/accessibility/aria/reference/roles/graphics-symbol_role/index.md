---
title: "ARIA: graphics-symbol ロール"
short-title: graphics-symbol
slug: Web/Accessibility/ARIA/Reference/Roles/graphics-symbol_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`graphics-symbol` ロールは、具体的な視覚的外観より意味が重要である、単純な意味やカテゴリを伝えるグラフィックオブジェクトを識別します。

> [!NOTE]
> `graphics-symbol` ロールは、[WAI-ARIA Graphics Module](https://w3c.github.io/graphics-aria/)<sup>(英語)</sup> 仕様書で定義されています。
> コアの [WAI-ARIA](https://w3c.github.io/aria/)<sup>(英語)</sup> 仕様書には含まれていません。

## 解説

`graphics-symbol` ロールは、意味を持ち、単一の単位として機能する、分割できないシンボルとして要素を識別します。地図、グラフ、図など、より大きなグラフィック構造の一部である場合もあります。

`graphics-symbol` ロールは、単純な意味を持つシンボルに対する [`img`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/img_role) ロールのサブクラスです。一方、`img` には詳細な説明が必要な場合があります。

### すべての子孫はプレゼンテーションとして扱われる

`graphics-symbol` の子要素は、支援技術に個別には公開されません。子要素に意味のあるテキストがあれば、シンボルのアクセス可能な名前に含めてください。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) または [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label)
  - : `graphics-symbol` にはアクセス可能な名前が必須です。ラベルを参照するには `aria-labelledby` を使い、直接指定するには `aria-label` を使ってください。
- [`aria-roledescription`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-roledescription)
  - : 構造化された記号言語の一部として使う場合、この属性でシンボルの種類を、個々のシンボルの名前や説明とは別に示すことができます。

## ベストプラクティス

装飾的なグラフィックには、このロールを使わないでください。代わりに `aria-hidden="true"` を使ってください。

内部構造を持つ複雑なグラフィックには、このロールを使わないでください。代わりに [`graphics-object`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-object_role) を使ってください。

## 例

駐車スペースを表す各シンボルは、矩形とテキストを 1 つの {{SVGElement("g")}} 要素にまとめています。`graphics-symbol` ロールにより、この組み合わせは支援技術にとって 1 つのオブジェクトとなり、その意味は `aria-label` で指定されます。外側の {{SVGElement("svg")}} がグラフィック文書としての意味を提供します。

```html
<svg aria-label="駐車場" viewBox="0 0 700 220">
  <title>指定駐車スペースのある駐車場</title>
  <g role="graphics-symbol" aria-label="空き駐車スペース">
    <rect
      x="90"
      y="50"
      width="100"
      height="150"
      fill="#3986ca"
      stroke="black"
      stroke-width="3" />
    <text
      x="140"
      y="135"
      text-anchor="middle"
      fill="black"
      font-size="35"
      font-weight="bold">
      P
    </text>
    <text x="140" y="180" text-anchor="middle" fill="black" font-size="18">
      空き
    </text>
  </g>
  <g role="graphics-symbol" aria-label="予約済み駐車スペース">
    <rect
      x="290"
      y="50"
      width="100"
      height="150"
      fill="#cac539"
      stroke="black"
      stroke-width="3" />
    <text
      x="340"
      y="135"
      text-anchor="middle"
      fill="black"
      font-size="35"
      font-weight="bold">
      P
    </text>
    <text x="340" y="180" text-anchor="middle" fill="black" font-size="18">
      予約済み
    </text>
  </g>
  <g role="graphics-symbol" aria-label="利用できない駐車スペース">
    <rect
      x="490"
      y="50"
      width="100"
      height="150"
      fill="#b3b3b3"
      stroke="black"
      stroke-width="3" />
    <text
      x="540"
      y="135"
      text-anchor="middle"
      fill="black"
      font-size="35"
      font-weight="bold">
      P
    </text>
    <circle
      cx="540"
      cy="123"
      r="32"
      fill="none"
      stroke="black"
      stroke-width="4" />
    <line x1="517" y1="100" x2="563" y2="146" stroke="black" stroke-width="4" />
    <text x="540" y="180" text-anchor="middle" fill="black" font-size="16">
      利用不可
    </text>
  </g>
</svg>
```

{{EmbedLiveSample('例', 600, 250)}}

## 仕様書

{{Specifications}}

## 関連情報

- {{SVGElement('svg')}} 要素
- [ARIA in HTML](https://w3c.github.io/html-aria/)<sup>(英語)</sup>
- [ARIA: `graphics-document` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-document_role)
- [ARIA: `graphics-object` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-object_role)
- [ARIA: `figure` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/figure_role)
- [ARIA: `img` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/img_role)
- [HTML での ARIA 使用に関する注意事項](https://w3c.github.io/using-aria/)<sup>(英語)</sup>
