---
title: glyph-orientation-vertical
slug: Web/SVG/Reference/Attribute/glyph-orientation-vertical
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

**`glyph-orientation-vertical`** 属性は、各{{Glossary("glyph", "グリフ")}}がレンダリングされる際の現在のテキスト位置の進み量に影響します。

インラインの進行方向が垂直で、`glyph-orientation-vertical` の向き角度が 180 度の倍数である場合、現在のテキスト位置はグリフの垂直メトリクスに従って増加します。それ以外の場合、角度が 180 度の倍数でないときは、現在のテキスト位置はグリフの水平メトリクスに従って増加します。

この属性は、垂直の {{SVGAttr("writing-mode")}} で記述されたテキストにのみ適用されます。

> [!NOTE]
> プレゼンテーション属性であるため、`glyph-orientation-vertical` には対応する CSS プロパティ {{cssxref("glyph-orientation-vertical")}} があります。両方が指定された場合、CSS プロパティが優先されます。

この属性は以下の SVG 要素で使用できます。

- {{SVGElement("textPath")}}
- {{SVGElement("text")}}
- {{SVGElement("tspan")}}

## コンテキストのメモ

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code>auto</code> |
        <code
          ><a href="/ja/docs/Web/SVG/Guides/Content_type#angle"
            >&#x3C;angle></a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>auto</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

- `auto`
  - : 全角の表意文字と全角のラテン文字は、グリフの向きを 0 度に設定します。表意文字の句読点や、横書きと縦書きで異なる字形を持つ表意文字などは、グリフの縦書き字形を使用します。全角でない文字は、グリフの向きを 90 度に設定します。

    この向きの変更規則は、第 1 レベルの非表意文字にのみ適用されます。それ以降の書字方向の入れ子や双方向処理は、第 1 レベルの回転に基づいて行われます。

    > [!NOTE]
    > この「回転」した方法で設定されたテキストには、その言語や文字体系で一般的な合字、グリフの組み合わせ、並べ替えが含まれる場合があります。（この表示形式は、自動合字の形成や同様の文脈依存の字形変化を無効にはしません）。

    自動的に回転させる文字の判断は、ユーザーエージェントによって異なる場合があります。この判断は、国、言語、文字体系、文字の属性、フォント、文字の文脈などの複雑な相互作用に基づいて行われます。

- `<angle>`
  - : 角度の値は 0、90、180、270 度に制限されています。それ以外の角度が指定された場合、許可された値のうち最も近い値に丸められます。
    `0deg` の値は、すべてのグリフの上端が基準方向を向くように設定されることを示します。`90deg` の値は、基準方向から時計回りに 90 度の方向を示します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
