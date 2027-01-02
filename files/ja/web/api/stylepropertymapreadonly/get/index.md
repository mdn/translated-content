---
title: "StylePropertyMapReadOnly: get() メソッド"
short-title: get()
slug: Web/API/StylePropertyMapReadOnly/get
l10n:
  sourceCommit: edc9ab5479d1253d9edd93bfe90dd1d100605c26
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`get()`** は {{domxref("StylePropertyMapReadOnly")}} インターフェイスのメソッドで、指定されたプロパティの第一の値について {{domxref("CSSStyleValue")}} の派生オブジェクトを返します。

複数の値を持つことができる CSS プロパティ（{{cssxref("background-image")}} や {{cssxref("transition")}} など）のすべての値を取得するには、{{domxref("StylePropertyMapReadOnly.getAll", "getAll()")}} を使用してください。

## 構文

```js-nolint
get(property)
```

### 引数

- `property`
  - : プロパティの名前です。
    カスタムプロパティ名（`--` で始まる名前）は大文字小文字が区別されますが、標準のプロパティ名は区別されません。

### 返値

{{domxref("CSSStyleValue")}} の派生オブジェクト、または `property` がマップ内に値を持たない場合は {{jsxref("undefined")}} です。

返されるオブジェクトの具体的な型は、プロパティとその値に依存します。
たとえば、キーワードが代入されたプロパティは {{domxref("CSSKeywordValue")}} を返す可能性があります。また、数学的な演算の結果が代入されたプロパティは {{domxref("CSSMathSum")}} を返す可能性があります。

### 例外

- {{jsxref("TypeError")}}
  - : `property` が有効な CSS プロパティ名でない場合に発生します。

## 例

### 基本的な使い方

この例では、いくつかのプロパティとその値を取得する方法を示します。

#### HTML

まず、段落内にリンクを作成します。

```html
<p>
  <a href="https://example.com">リンク</a>
</p>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

CSS は段落の `font-weight` にスタイルを設定し、リンクの色にカスタムプロパティを定義して使用します。

```css
p {
  font-weight: bold;
}
a {
  --color: red;
  color: var(--color);
}
```

```css hidden
#log {
  height: 100px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

要素の [`computedStyleMap()`](/ja/docs/Web/API/Element/computedStyleMap) を呼び出してスタイルマップ、つまり `StylePropertyMapReadOnly` オブジェクトを取得します。
関心のあるプロパティの配列を作成し、`StylePropertyMapReadOnly` の `get()` メソッドを使用してそれらの値のみを記録します。

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText += `${text}\n`;
}
```

```js
// 要素とスタイルマップを取得
const myElement = document.querySelector("a");
const styleMap = myElement.computedStyleMap();

// 関心のあるプロパティの配列
const properties = ["font-weight", "border-left-color", "color", "--color"];

// 関心のあるプロパティごとに値を記録
for (const property of properties) {
  log(`${property}: ${styleMap.get(property)}`);
}
```

#### 結果

{{EmbedLiveSample("基本的な使い方", 120, 200)}}

### 異なる値型の取得

この例では、プロパティとその値によって `get()` が異なる型のオブジェクトを返す可能性があることを示します。

まず、CSS を使用して要素にいくつかの異なるプロパティを適用します。
続いて JavaScript でそれらを読み取り、各プロパティのコンストラクター名と値を記録します。
記録コード自体はデモンストレーションの一部ではないため、ここでは非表示にしています。

#### HTML

まず、スタイルを追加する対象となる `demoBox` の id を持つ {{htmlelement("div")}} を定義します。

```html
<div id="demoBox">テキスト</div>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

```css
#demoBox {
  --my-custom-property: "some text";
  opacity: 0.5;
  width: calc(30% - 20px);
  display: block;
  transform: translate(10px, 10px);
}
```

```css hidden
#log {
  height: 330px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

次に [`computedStyleMap()`](/ja/docs/Web/API/Element/computedStyleMap) を使用してデモボックスの `StylePropertyMapReadOnly` オブジェクトを取得し、追加した各プロパティを反復処理して、コンストラクター名と値を記録します。

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText += `${text}\n`;
}
```

```js
const styleMap = document.querySelector("#demoBox").computedStyleMap();
const properties = [
  "opacity",
  "display",
  "width",
  "transform",
  "--my-custom-property",
];

for (const property of properties) {
  const value = styleMap.get(property);
  log(property);
  log(`  type: ${value.constructor.name}`);
  log(`  value: ${value}\n`);
}
```

#### 結果

{{EmbedLiveSample("異なる値型の取得", 120, 400)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("StylePropertyMapReadOnly.getAll", "getAll()")}}
- {{domxref("StylePropertyMapReadOnly.has", "has()")}}
- [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API)
- [Houdini の学習: CSS 型付きオブジェクトモデル](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)
