---
title: "`scroll-timeline-name` プロパティ"
short-title: scroll-timeline-name
slug: Web/CSS/Reference/Properties/scroll-timeline-name
l10n:
  sourceCommit: 880c2c4b113c6fe127ca3ae3603a56ef7a2eb9a6
---

**`scroll-timeline-name`** は [CSS](/ja/docs/Web/CSS) のプロパティで、[名前付きスクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#名前付きスクロール進行タイムライン)の名前を定義します。

## 構文

```css
/* キーワード値 */
scroll-timeline-name: none;

/* 名前付きタイムライン */
scroll-timeline-name: --custom_name_for_timeline;

/* グローバル値 */
scroll-timeline-name: inherit;
scroll-timeline-name: initial;
scroll-timeline-name: revert;
scroll-timeline-name: revert-layer;
scroll-timeline-name: unset;
```

### 値

このプロパティには、次のいずれかの値を指定します。

- `none`
  - : このタイムラインには名前がありません。
- `<dashed-ident>`
  - : スクロール進行タイムラインの名前を定義する任意のカスタム識別子で、{{cssxref("animation-timeline")}} プロパティで参照できます。

## 解説

`scroll-timeline-name` プロパティは、スクロール可能な要素（_スクローラー_）を上下（または左右）にスクロールすることで進行する、*名前付きスクロール進行タイムライン*の名前を定義します。

`scroll-timeline-name` プロパティは、タイムラインを提供するスクローラーに設定します。この名前は、スクロール操作によるアニメーションの進行を制御するコンテナー要素を示すため、{{cssxref("animation-timeline")}} 宣言で参照します。

要素が軸方向のサイズでコンテナーからはみ出さない場合、またはオーバーフローが非表示またはクリップされている場合、タイムラインは作成されません。

`scroll-timeline-name` プロパティは、{{cssxref("scroll-timeline-axis")}} プロパティとともに、一括指定の {{cssxref("scroll-timeline")}} プロパティで設定することもできます。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 名前付きスクロール進行タイムラインのアニメーションの作成

この例では、`--square-timeline` という名前のスクロールタイムラインを `container` という ID を持つ要素に `scroll-timeline-name` プロパティを使用して定義しています。
これを `#square` 要素のアニメーションに適用するには、 `animation-timeline: --square-timeline` を使用します。

#### HTML

この例の HTML は次の通りです。

```html
<div id="container">
  <div id="square"></div>
  <div id="stretcher"></div>
</div>
```

#### CSS

コンテナー用の CSS では、`--square-timeline` という名前のスクロールタイムラインのソースとして、`scroll-timeline-name` プロパティを使用して設定します。既定で縦軸を使用するので、[スクロールバー軸](/ja/docs/Web/CSS/Reference/Properties/scroll-timeline-axis)は定義しません。

コンテナーの高さは `300px` に設定し、コンテナーがはみ出した場合は垂直スクロールバーを作成するように設定します（下記の `stretcher` 要素の CSS `height` ルールはコンテンツをコンテナーからはみ出させます）。

```css
#container {
  height: 300px;
  overflow-y: scroll;
  scroll-timeline-name: --square-timeline;
  position: relative;
}
```

下記の CSS は `animation-timeline` プロパティで指定されたタイムラインに従って回転する正方形を定義しています（このプロパティは上記の `--square-timeline` タイムラインに設定されています）。

```css
#square {
  background-color: deeppink;
  width: 100px;
  height: 100px;
  margin-top: 100px;
  animation-name: rotateAnimation;
  animation-duration: 1ms; /* Firefox では、アニメーションを適用するために必要 */
  animation-timeline: --square-timeline;
  position: absolute;
  bottom: 0;
}

#stretcher {
  height: 600px;
  background: #dedede;
}

@keyframes rotateAnimation {
  from {
    transform: rotate(0deg);
  }

  to {
    transform: rotate(360deg);
  }
}
```

`stretcher` の CSS ルールでは、ブロックの高さを `600px` に設定します。これにより、コンテナー要素をはみ出すコンテンツが作成され、スクロールバーが作成されます。
この要素がなければ、コンテナーからコンテンツがはみ出さないので、スクロールバーが存在せず、したがってアニメーションタイムラインに関連付けるスクロールタイムラインも存在しません。

#### 結果

垂直バーをスクロールすると、正方形がアニメーションします。

{{EmbedLiveSample("Creating_a_named_scroll_progress_timeline_animation", "100%", "320px")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("animation-timeline")}}
- {{cssxref("scroll-timeline")}}, {{cssxref("scroll-timeline-axis")}}
- {{cssxref("timeline-scope")}}
- [スクロール駆動アニメーションのタイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines)
- [CSS スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Scroll-driven_animations)
