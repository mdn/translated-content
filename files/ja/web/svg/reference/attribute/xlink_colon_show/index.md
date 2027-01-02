---
title: xlink:show
slug: Web/SVG/Reference/Attribute/xlink:show
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

**`xlink:show`** 属性は、リンク先のリソースをどのように開くかを示します。この属性は {{Glossary("XLink")}} 対応のプロセッサー向けです。競合した場合は、より広い範囲の値を表すことができる {{SVGAttr("target")}} 属性が優先されます。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("a")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code>new</code> | <code>replace</code> | <code>embed</code> |
        <code>other</code> | <code>none</code>
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>replace</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

- `new`
  - : リンク先のリソースを新しいウィンドウまたはタブで開くことを指定します。これは、HTML の {{HTMLElement("a")}} 要素で [target](/ja/docs/Web/HTML/Reference/Elements/a#target) に `_blank` を設定した場合の効果と似ています。
- `replace`
  - : リンク先のリソースを現在のウィンドウまたはタブで開くことを指定します。これは、HTML の {{HTMLElement("a")}} 要素で [target](/ja/docs/Web/HTML/Reference/Elements/a#target) に `_self` を設定した場合の効果と似ています。
- `embed`
  - : リソースへリンクする代わりに、そのリソースを読み込み、文書内に表示することを指定します。これは、HTML の {{HTMLElement("img")}} 要素による効果と似ています。
- `other`
  - : リンク内に存在するほかのマークアップ、すなわち {{SVGAttr("target")}} 属性が動作を決定することを示します。
- `none`
  - : リンク先のリソースを参照する方法の指定がないことを示します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [XLink 仕様における `xlink:show` 属性の定義](https://www.w3.org/TR/xlink/#show-att)<sup>(英語)</sup>
