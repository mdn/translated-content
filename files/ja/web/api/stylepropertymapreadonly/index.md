---
title: StylePropertyMapReadOnly
slug: Web/API/StylePropertyMapReadOnly
l10n:
  sourceCommit: 81a384e18b61c1d1b23d7f58f1fbd8ec3af45558
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`StylePropertyMapReadOnly`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API) のインターフェイスで、 {{domxref("CSSStyleDeclaration")}} の代替となる読み取り専用の CSS 宣言ブロックの表現を提供します。このインターフェイスのインスタンスを取得するには、 {{domxref('Element.computedStyleMap','Element.computedStyleMap()')}} を使用してください。

## インスタンスプロパティ

- {{domxref('StylePropertyMapReadOnly.size')}} {{ReadOnlyInline}}
  - : `StylePropertyMapReadOnly` オブジェクトの大きさを表す符号なし整数を返します。

## インスタンスメソッド

- {{domxref('StylePropertyMapReadOnly.entries()')}}
  - : このオブジェクト自身の列挙可能なプロパティ `[key, value]` の組を、 {{jsxref("Statements/for...in", "for...in")}} ループが提供するものと同じ順序で配列として返します（違いは、 for-in ループがプロトタイプチェーン内のプロパティも列挙することです）。
- {{domxref('StylePropertyMapReadOnly.forEach()')}}
  - : 指定された関数を `StylePropertyMapReadOnly` のそれぞれの要素について 1 回ずつ実行します。
- {{domxref('StylePropertyMapReadOnly.get()')}}
  - : 指定されたプロパティの値を返します。
- {{domxref('StylePropertyMapReadOnly.getAll()')}}
  - : 指定されたプロパティの値を含む {{domxref("CSSStyleValue")}} オブジェクトの配列を返します。
- {{domxref('StylePropertyMapReadOnly.has()')}}
  - : 指定されたプロパティが `StylePropertyMapReadOnly` オブジェクトにあるかどうかを示します。
- {{domxref('StylePropertyMapReadOnly.keys()')}}
  - : `StylePropertyMapReadOnly` 内のそれぞれの項目のキーを含む新しい配列イテレーターを返します。
- {{domxref('StylePropertyMapReadOnly.values()')}}
  - : `StylePropertyMapReadOnly` 内のそれぞれのインデックスの値を含む新しい配列イテレーターを返します。

## 例

### 基本的な使い方

観察するための要素を用意します。

```html
<p>
  これは、いくつかのテキストを含む段落です。 CSS
  を追加することもできますし、しないこともできます。スタイルマップには、既定のものと継承されたすべての
  CSS プロパティ値が含まれます。
</p>
<dl id="output"></dl>
```

出力をよりよく示すため、カスタムプロパティの CSS を少々追加します。

```css
p {
  --some-variable: 1.6em;
  --some-other-variable: translateX(33vw);
  --another-variable: 42;
  line-height: var(--some-variable);
}
```

JavaScript を追加して段落を取得し、 {{domxref('Element.computedStyleMap()')}} を使って、すべての既定の CSS プロパティ値の定義リストを返します。

```js
// 要素を取得
const myElement = document.querySelector("p");

// 入力する <dl> を取得
const stylesList = document.querySelector("#output");

// computedStyleMap() ですべての計算済みスタイルを取得
const stylePropertyMap = myElement.computedStyleMap();

// すべてのプロパティと値のマップを反復処理して、それぞれ <dt> と <dd> を追加
for (const [prop, val] of stylePropertyMap) {
  // プロパティ
  const cssProperty = document.createElement("dt");
  cssProperty.innerText = prop;
  stylesList.appendChild(cssProperty);

  // 値
  const cssValue = document.createElement("dd");
  cssValue.innerText = val;
  stylesList.appendChild(cssValue);
}
```

{{EmbedLiveSample("Examples", 120, 300)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
