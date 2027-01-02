---
title: CSS カスタムハイライト API
short-title: Custom highlight API
slug: Web/CSS/Guides/Custom_highlight_API
l10n:
  sourceCommit: c26d4cc8e9b10c504587531c49fa82b7b646be18
---

**CSS カスタムハイライト API** モジュールは、基盤となる DOM 構造に影響を与えることなく、範囲オブジェクトで定義された特定のテキスト範囲をプログラムで対象にする方法を提供します。範囲オブジェクトは `::highlight()` 擬似要素で選択し、ハイライトのスタイルを追加したり削除したりできます。このモジュールの機能を使うと、テキストエディターがスペルミスや文法エラーをハイライトし、コードエディターが構文エラーをハイライトするのと同じような効果を作成できます。

CSS カスタムハイライト API は、{{cssxref('::selection')}}、{{cssxref('::spelling-error')}}、{{cssxref('::grammar-error')}}、{{cssxref('::target-text')}} など、ほかのハイライト擬似要素の概念を拡張します。この API では、ブラウザーが定義した範囲に限定されず、任意のテキスト範囲（JavaScript では {{domxref('Range')}} オブジェクトとして定義）を作成し、CSS でスタイルを設定できます。

## カスタムハイライト API の動作

CSS カスタムハイライト API を使ってウェブページ上のテキスト範囲にスタイルを設定するには、{{domxref("Range")}} オブジェクトを作成し、その範囲を持つ {{domxref("Highlight")}} オブジェクトを作成します。{{domxref("HighlightRegistry.set()")}} メソッドを使ってハイライトを登録すると、{{cssxref("::highlight()")}} 擬似要素でその範囲を選択できます。`set()` メソッドで定義した名前を `::highlight()` 擬似要素のセレクターの引数として使い、その範囲を選択します。`::highlight()` 擬似要素で選択した範囲には、[限られた数のプロパティ](/ja/docs/Web/CSS/Reference/Selectors/::highlight#利用可能なプロパティ)でスタイルを設定できます。

```html-nolint hidden
<h1>道順</h1>
<h2>リンカーン記念館からマーティン・ルーサー・キング・ジュニア記念碑まで</h2>
<ol><li>リンカーン記念館サークル通りを南へ進む</li
  ><li>右折してインディペンデンス通りへ進む</li
  ><li>左折してインディペンデンス通りへ進む</li
  ><li>右折してウェストベイスン通りへ進む</li
  ><li>インディペンデンス通り 64 番地に着いたら上を見上げる</li>
</ol>
<hr />
<label
  >完了した手順の数:
  <input type="number" min="0" max="5" value="0" id="currentStep" />
</label>
```

この例では、JavaScript で定義した `steps` ハイライト範囲に取り消し線を引くために、{{cssxref("text-decoration")}} プロパティを使います。

```css
::highlight(steps) {
  text-decoration: line-through;
  color: blue;
}
```

開始ノードと終了ノード（この例では同じノード）を指定して `Range` を作成します。次に、CSS の `HighlightRegistry` インターフェイスの `set()` メソッドを使って、この範囲を `Highlight` として設定します。

```js
const rangeToHighlight = new Range();
const list = document.querySelector("ol");
rangeToHighlight.setStart(list, 0);
rangeToHighlight.setEnd(list, 0);

CSS.highlights.set("steps", new Highlight(rangeToHighlight));
```

イベントリスナーは、完了した手順の数が変わると、ハイライト範囲の終端を更新します。

```js
const currentPositionSlider = document.querySelector("input");
currentPositionSlider.addEventListener("change", (e) => {
  rangeToHighlight.setEnd(list, e.target.value);
});
```

{{ EmbedLiveSample('カスタムハイライト API の動作', 700, 300) }}

## リファレンス

### 擬似要素

- {{CSSXref("::highlight()")}}

### インターフェイス

- {{domxref("Highlight")}}
- {{domxref("HighlightRegistry")}}

### インターフェイスの拡張

このモジュールは、ほかの仕様書で定義されているインターフェイスにプロパティとメソッドを追加します。

- {{domxref("CSS")}}
  - {{domxref("CSS.highlights")}}

## ガイド

- [CSS カスタムハイライト API](/ja/docs/Web/API/CSS_Custom_Highlight_API#概念と使い方)
  - : CSS カスタムハイライト API の概念と使い方を説明します。`Range` オブジェクトと `Highlight` オブジェクトの作成、`HighlightRegistry` を使ったハイライトの登録、`::highlight()` 擬似要素を使ったハイライトのスタイル設定を扱います。

## 関連する概念

- {{CSSXref("::grammar-error")}}
- {{CSSXref("::selection")}}
- {{CSSXref("::spelling-error")}}
- {{CSSXref("::target-text")}}
- {{domxref("AbstractRange")}} インターフェイス
- {{domxref("Range")}} インターフェイスと {{domxref("Range.range", "Range()")}} コンストラクター
- [テキストフラグメント](/ja/docs/Web/URI/Reference/Fragment/Text_fragments)
- {{domxref("FragmentDirective")}} インターフェイス

## 仕様書

{{Specifications}}

## 関連情報

- [CSS 擬似要素モジュール](/ja/docs/Web/CSS/Guides/Pseudo-elements)
- [CSS オブジェクトモデル (CSSOM)](/ja/docs/Web/API/CSS_Object_Model) API
