---
title: media
slug: Web/SVG/Reference/Attribute/media
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

**`media`** 属性は、スタイルシートを適用するために一致しなければならない[メディアクエリー](/ja/docs/Web/CSS/Guides/Media_queries)を指定します。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("style")}}

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 240 220" xmlns="http://www.w3.org/2000/svg">
  <style>
    rect {
      fill: black;
    }
  </style>
  <style media="(width >= 600px)">
    rect {
      fill: seagreen;
    }
  </style>

  <text y="15">効果を確認するにはウィンドウサイズを変更してみてください</text>
  <rect y="20" width="200" height="200" />
</svg>
```

{{EmbedLiveSample("例", "200", "200")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code
          ><a href="/ja/docs/Web/CSS/Reference/At-rules/@media#構文"
            >&#x3C;media-query-list></a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>all</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

- `<media-query-list>`
  - : この値は、スタイルシートを適用するために一致する必要があるメディアクエリーを保持します。

    指定されていない場合、スタイルシートは無条件に適用されます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
