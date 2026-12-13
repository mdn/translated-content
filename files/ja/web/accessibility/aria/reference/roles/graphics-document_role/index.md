---
title: "ARIA: graphics-document ロール"
short-title: graphics-document
slug: Web/Accessibility/ARIA/Reference/Roles/graphics-document_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`graphics-document` ロールは、コンテンツの視覚的な外観やレイアウトが意味を伝える種類の [`document`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/document_role) を識別します。

> [!NOTE]
> `graphics-document` ロールは、[WAI-ARIA Graphics Module](https://w3c.github.io/graphics-aria/)<sup>(英語)</sup> 仕様書で定義されています。
> コアの [WAI-ARIA](https://w3c.github.io/aria/)<sup>(英語)</sup> 仕様書には含まれていません。

## 解説

`graphics-document` ロールは、視覚的な表現が（通常は二次元で）意味を持つグラフィックのルート要素に適用されます。ユーザーは、アプリケーションを操作するよりも、このコンテンツを閲覧することが主に想定されています。

フローチャート、地図、図表、技術図面など、構造があり意味を持つグラフィックに一般に使われます。

`graphics-document` ロールは、類似のロールと次のように異なります。

- [`img`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/img_role) ロールを持つ要素とは異なり、`graphics-document` ロールを持つ要素には、リンクや他の対話的なウィジェットなど、意味を持つ子要素を含められます。
- 他の [`document`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/document_role) の種類と比べると、`graphics-document` は視覚的表現の意味上の重要性によって区別されます。
- [`graphics-object`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-object_role) とは異なり、`graphics-document` は自己完結しています。その意味は周囲のコンテンツに依存せず、子要素を解釈するためのコンテキストを提供します。

`graphics-document` は、地図に埋め込まれた棒グラフのように、別の `graphics-document` を含むことがあります。入れ子になった各 `graphics-document` は、ナビゲーションに独自のコンテキストを提供します。

意味を変えずに再配置できる個別の領域を持つ 1 つの大きなグラフィックを扱う場合は、各領域を独立した `graphics-document` として分離してください。これらの領域は [`figure`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/figure_role) ロールを使ってグループ化できます。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) または [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label)
  - : `graphics-document` にはアクセス可能な名前が必要です。目に見えるラベルがある場合は `aria-labelledby` を使い、ない場合は `aria-label` を使ってください。SVG では、{{SVGElement("title")}} 要素も名前を指定できます。

## ベストプラクティス

{{SVGElement("svg")}} のように、要素がネイティブな意味付けによってすでに `graphics-document` ロールを提供している場合は、このロールを明示的に追加しないでください。

装飾用の SVG グラフィックには `aria-hidden="true"` を使ってください。意味のある内部構造を持たないグラフィックには、アクセス可能な名前を付けて [`img`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/img_role) ロールを使ってください。HTML の画像には、ネイティブな {{HTMLElement("img")}} 要素と `alt` 属性を使ってください。

## 例

このフローチャートでは、CSS で配置した HTML 要素を使っています。ノードと矢印の配置が認証の流れを伝えるため、`graphics-document` ロールで図をグラフィック文書として識別しています。`aria-label` 属性がアクセス可能な名前を指定します。各矢印には `graphics-symbol` ロールと接続を説明するラベルがあるため、レイアウトを見なくてもフローを理解できます。

このグラフィックを {{SVGElement("svg")}} で実装する場合は、[SVG-AAM で `graphics-document` がデフォルトのロールとして定義されている](https://w3c.github.io/svg-aam/)<sup>(英語)</sup> ため、`role` の宣言は不要です。

```html
<div
  class="flowchart"
  role="graphics-document"
  aria-label="ユーザー認証のフローチャート">
  <div
    class="node start"
    role="graphics-object"
    aria-label="ユーザーログイン: 認証情報を入力">
    ユーザーログイン
  </div>
  <div
    class="arrow next"
    role="graphics-symbol"
    aria-label="認証情報を入力した後、有効かどうかを確認"></div>
  <div
    class="node decision"
    role="graphics-object"
    aria-label="有効？: 認証情報は有効ですか？">
    <span>有効？</span>
  </div>
  <div
    class="arrow yes"
    role="graphics-symbol"
    aria-label="はい: 認証情報が有効ならアクセスを許可">
    <span>はい</span>
  </div>
  <div class="node grant" role="graphics-object">アクセスを許可</div>
  <div
    class="arrow no"
    role="graphics-symbol"
    aria-label="いいえ: 認証情報が無効ならアクセスを拒否">
    <span>いいえ</span>
  </div>
  <div class="node deny" role="graphics-object">アクセスを拒否</div>
</div>
```

```css
.flowchart {
  position: relative;
  width: 500px;
  height: 300px;
  color: black;
  background: white;
  font-size: large;
}

.node {
  position: absolute;
  display: grid;
  place-items: center;
  box-sizing: border-box;
  width: 100px;
  height: 60px;
  border: 1px solid black;
}

.start {
  left: 200px;
  top: 30px;
  background: #3eca39;
}

.decision {
  left: 200px;
  top: 130px;
  border: none;
  background: black;
  clip-path: polygon(50% 0, 100% 50%, 50% 100%, 0 50%);
}

.decision::before {
  content: "";
  position: absolute;
  inset: 1px 2px;
  background: #cac539;
  clip-path: inherit;
}

.decision span {
  position: relative;
}

.grant {
  left: 290px;
  top: 220px;
  background: #86ca39;
}

.deny {
  left: 120px;
  top: 220px;
  color: white;
  background: #ca393e;
}

.arrow {
  position: absolute;
  height: 1.6px;
  background: black;
  transform-origin: left center;
}

.arrow::after {
  content: "";
  position: absolute;
  right: 0;
  top: -2.2px;
  border-top: 3px solid transparent;
  border-bottom: 3px solid transparent;
  border-left: 10px solid black;
}

.next {
  left: 250px;
  top: 90px;
  width: 40px;
  transform: rotate(90deg);
}

.yes {
  left: 280px;
  top: 172px;
  width: 77px;
  transform: rotate(39deg);
}

.no {
  left: 220px;
  top: 172px;
  width: 69px;
  transform: rotate(136deg);
}

.arrow span {
  position: absolute;
  left: 25px;
}

.yes span {
  top: -22px;
  transform: rotate(-39deg);
}

.no span {
  top: 8px;
  transform: rotate(-136deg);
}
```

{{EmbedLiveSample('Examples', 600, 350)}}

## 仕様書

{{Specifications}}

## 関連情報

- {{SVGElement('svg')}} 要素
- [ARIA in HTML](https://w3c.github.io/html-aria/)<sup>(英語)</sup>
- [ARIA: `graphics-symbol` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-symbol_role)
- [ARIA: `graphics-object` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-object_role)
- [ARIA: `figure` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/figure_role)
- [HTML での ARIA 使用に関する注意事項](https://w3c.github.io/using-aria/)<sup>(英語)</sup>
