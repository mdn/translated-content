---
title: target
slug: Web/SVG/Reference/Attribute/target
l10n:
  sourceCommit: 7615562a3689a3e23a2b6b623597f4391740a53e
---

**`target`** 属性は、親文書が HTML または XHTML 文書内に埋め込まれている場合やタブブラウザーで表示されている場合など、終了リソースに複数の候補となるターゲットがあるときに使用します。この属性は、リンクを有効化したときに文書を開く閲覧コンテキスト（ブラウザーのタブ、(X)HTML の iframe または object 要素など）の名前を指定します。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("a")}}

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}

text {
  font:
    20px "Helvetica",
    "Arial",
    sans-serif;
  fill: blue;
  text-decoration: underline;
}
```

```html
<svg viewBox="0 0 300 120" xmlns="http://www.w3.org/2000/svg">
  <a href="https://developer.mozilla.org" target="_self">
    <text x="0" y="20">iframe 内でリンクを開く</text>
  </a>
  <a href="https://developer.mozilla.org" target="_blank">
    <text x="0" y="60">新しいタブやウィンドウで開く</text>
  </a>
  <a href="https://developer.mozilla.org" target="_top">
    <text x="0" y="100">現在のタブやウィンドウで開く</text>
  </a>
</svg>
```

{{EmbedLiveSample("例", "300", "120")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code>_self</code> | <code>_parent</code> | <code>_top</code> |
        <code>_blank</code> | <code>&#x3C;XML-Name></code>
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>_self</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

- `_replace` {{deprecated_inline}}
  - : リンク先のコンテンツが、現在の SVG 画像と同じフレーム内の同じ矩形領域にある現在の SVG 画像と置き換えられます。

    > [!NOTE]
    > この値は十分に実装されず、閲覧コンテキストの HTML 定義の変更により、`_replace` と `_self` の区別は不要になりました。現在の SVG 文書を置き換えるには `_self` を使用してください。

- `_self`
  - : リンク先のコンテンツが、現在の SVG 画像と同じ閲覧コンテキスト内にある現在の SVG 画像と置き換えられます。
- `_parent`
  - : SVG 画像の親閲覧コンテキストが存在し、この文書から安全にアクセスできる場合、その親閲覧コンテキストがリンク先のコンテンツで置き換えられます。
- `_top`
  - : アクティブなウィンドウまたはタブ全体のコンテンツが存在し、この文書から安全にアクセスできる場合、リンク先のコンテンツで置き換えられます。
- `_blank`
  - : この文書から安全に実行できる場合、リンク先のコンテンツを表示するために、名前のない新しいウィンドウまたはタブが要求されます。ユーザーエージェントが複数ウィンドウやタブに対応していない場合、結果は `_top` と同じになります。
- `<XML-Name>`
  - : リンク先のコンテンツを表示する閲覧コンテキスト（タブ、インラインフレーム、オブジェクトなど）の名前を指定します。この名前を持つコンテキストがすでに存在し、この文書から安全にアクセスできる場合は再利用され、既存のコンテンツが置き換えられます。存在しない場合は作成されます（名前を持つ点を除いて `_blank` と同じです）。HTML で有効な閲覧コンテキスト名の要件を満たすため、名前は有効な XML Name \[XML11] であり、アンダースコア (U+005F LOW LINE) で始めてはいけません。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
