---
title: "`<percentage>` データ型"
short-title: <percentage>
slug: Web/CSS/Reference/Values/percentage
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<percentage>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、パーセント値による割合を表します。要素の親オブジェクトからの相対的な寸法を定義するためによく使われます。{{CSSxRef("width")}}、{{CSSxRef("height")}}、{{CSSxRef("margin")}}、{{CSSxRef("padding")}}、{{CSSxRef("font-size")}} など、たくさんのプロパティでパーセント値を使うことができます。

> [!NOTE]
> 継承されるのは計算値だけです。親要素のプロパティでパーセント値が使われても、継承したプロパティではパーセント値ではなく、実際の値（{{CSSxRef("&lt;length&gt;")}} 値の場合はピクセル単位の幅など）にのみアクセスできます。

## 構文

`<percentage>` データ型は、{{CSSxRef("&lt;number&gt;")}} とそれに続くパーセント記号 (`%`) から成ります。任意で、数値の前に `+` または `-` を 1 つ付けることもできます。ただし、負の値が有効でないプロパティもあります。他の CSS の寸法値と同様、符号と数値の間に空白はありません。

## 補間

アニメーション時、`<percentage>` データ型の値は実数（浮動小数点数）として{{Glossary("interpolation", "補間")}}されます。補間の速度は、アニメーションに関連付けられた[イージング関数](/ja/docs/Web/CSS/Reference/Values/easing-function)で決まります。

## 例

### 幅と左マージン

```html
<div class="container">
  <div class="box1">幅: 50%、左マージン: 20%</div>
  <div class="box2">幅: 30%、左マージン: 60%</div>
</div>
```

```css
.container {
  background-color: navy;
}

.box1 {
  width: 50%;
  margin-left: 20%;
  background-color: chartreuse;
}

.box2 {
  width: 30%;
  margin-left: 60%;
  background-color: pink;
}
```

{{EmbedLiveSample('Width_and_margin-left', '600', 140)}}

### font-size

```html
<div class="container">
  <p>標準サイズのテキスト (18px)</p>
  <p><span class="half">50% (9px)</span></p>
  <p><span class="double">200% (36px)</span></p>
</div>
```

```css
.container {
  font-size: 18px;
}

.half {
  font-size: 50%;
}

.double {
  font-size: 200%;
}
```

{{EmbedLiveSample('Font-size', 'auto', 160)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("&lt;length-percentage&gt;")}}
- [CSS 値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)モジュール
