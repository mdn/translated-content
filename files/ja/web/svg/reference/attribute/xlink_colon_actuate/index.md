---
title: xlink:actuate
slug: Web/SVG/Reference/Attribute/xlink:actuate
l10n:
  sourceCommit: 8ae90c06d95ae6d0ccae0feb06ccab676fafbd24
---

**`xlink:actuate`** 属性は、参照元リソースから参照先リソースへの移動のタイミングを定義します。この属性は次の SVG 要素で使用できます。

- {{SVGElement("a")}}

> [!NOTE]
> SVG 2では `xlink` 名前空間が不要になりました。`xlink:actuate` 属性は廃止されたため、新しい SVG コンテンツでは使用しないでください。

> [!NOTE]
> XLink 仕様では `xlink:actuate` 属性に複数の値を定義していますが、SVG の {{SVGElement("a")}} 要素では、この値は `onRequest` に固定されています。

## 例

```html
<svg viewBox="0 0 160 20" xmlns="http://www.w3.org/2000/svg">
  <a xlink:actuate="onRequest" xlink:href="https://example.com/">
    <text x="10" y="15">MDN Web Docs</text>
  </a>
</svg>
```

{{EmbedLiveSample("例", "300", "100")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td><code>onLoad</code> | <code>onRequest</code> | <code>other</code> | <code>none</code></td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>onRequest</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

- `onRequest`
  - : 参照元リソースの読み込み後、ユーザーがイベントを発生させたときに、参照元リソースから参照先リソースへ移動します。
- `onLoad`
  - : 参照元リソースの読み込み時に直ちに参照先リソースへ移動します。
- `other`
  - : `onLoad` または `onRequest` 以外の動作を使用します。
- `none`
  - : 参照先リソースへ移動しません。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{SVGAttr("href")}}
- {{SVGElement("a")}}
