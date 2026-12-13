---
title: "ARIA: graphics-object ロール"
short-title: graphics-object
slug: Web/Accessibility/ARIA/Reference/Roles/graphics-object_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`graphics-object` ロールは、意味を持つ独立したオブジェクトまたはサブコンポーネントを表す [`graphics-document`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-document_role) 内のセクションを識別します。

> [!NOTE]
> `graphics-object` ロールは、[WAI-ARIA Graphics Module](https://w3c.github.io/graphics-aria/)<sup>(英語)</sup> 仕様書で定義されています。
> コアの [WAI-ARIA](https://w3c.github.io/aria/)<sup>(英語)</sup> 仕様書には含まれていません。

## 解説

`graphics-object` ロールは、地図上の領域、グラフの棒、図のノードなど、大きなグラフィックの独立した一部分を識別します。`graphics-object` は、それ自体が入れ子になったサブコンポーネントを含むこともあります。[`graphics-document`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-document_role) と異なり、自己完結している必要はなく、独立したナビゲーションコンテキストを導入することもありません。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) または [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label)
  - : アクセス可能な名前は必須ではなく、要素のコンテンツから取得することもできます。ラベルを参照するには `aria-labelledby` を使い、直接指定するには `aria-label` を使ってください。

## ベストプラクティス

互いに独立したオブジェクトの集合を表すコンテナー要素には、代わりに [`group`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/group_role) または [`list`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/list_role) ロールを使ってください。

スタイル設定やレイアウトだけを目的とするグループ化要素には、このロールを割り当てないでください。そのような場合はロールを省略するか、`none` または `presentation` を使ってください。

## 例

この簡略化した地図では、大陸はそれぞれ、図形とテキストラベルを含む独立したオブジェクトです。`graphics-object` ロールは、各 {{SVGElement("g")}} を子要素を保持したまま地図の意味のある一部として識別します。要素の位置やスタイル設定だけに使うグループには、このロールは必要ありません。外側の {{SVGElement("svg")}} がグラフィック文書としての意味を提供します。

```html
<svg aria-label="主要な大陸を示す世界地図" viewBox="0 0 900 420">
  <title>簡略化した世界地図</title>
  <g role="graphics-object">
    <circle cx="700" cy="130" r="120" fill="#3eca39" stroke="black" />
    <text x="700" y="137" fill="black" text-anchor="middle">アジア</text>
  </g>
  <g role="graphics-object">
    <circle cx="400" cy="70" r="50" fill="#7d39ca" stroke="black" />
    <text x="400" y="77" fill="white" text-anchor="middle">ヨーロッパ</text>
  </g>
  <g role="graphics-object">
    <circle cx="400" cy="260" r="100" fill="#ca7d39" stroke="black" />
    <text x="400" y="267" fill="black" text-anchor="middle">アフリカ</text>
  </g>
  <g role="graphics-object">
    <circle cx="120" cy="70" r="65" fill="#ca393e" stroke="black" />
    <text x="120" y="77" fill="white" text-anchor="middle">北アメリカ</text>
  </g>
  <g role="graphics-object">
    <circle cx="120" cy="260" r="60" fill="#39ca7d" stroke="black" />
    <text x="120" y="267" fill="black" text-anchor="middle">南アメリカ</text>
  </g>
  <g role="graphics-object">
    <circle cx="760" cy="350" r="50" fill="#cac539" stroke="black" />
    <text x="760" y="357" fill="black" text-anchor="middle">
      オーストラリア
    </text>
  </g>
</svg>
```

{{EmbedLiveSample('例', 600, 360)}}

## 仕様書

{{Specifications}}

## 関連情報

- {{SVGElement('svg')}} 要素
- [ARIA in HTML](https://w3c.github.io/html-aria/)<sup>(英語)</sup>
- [ARIA: `graphics-document` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-document_role)
- [ARIA: `graphics-symbol` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-symbol_role)
- [ARIA: `group` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/group_role)
- [HTML での ARIA 使用に関する注意事項](https://w3c.github.io/using-aria/)<sup>(英語)</sup>
