---
title: CSSNumericValue
slug: Web/API/CSSNumericValue
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSNumericValue`** は [CSS 型付きオブジェクトモデル API](/ja/docs/Web/API/CSS_Typed_OM_API) のインターフェイスで、`10px`、`50%`、`calc(1px + 2em)` などの CSS 数値を表すオブジェクトの基底インターフェイスです。
基本的な算術、値の比較、単位の変換に共通のメソッドを提供します。

> [!NOTE]
> `CSSNumericValue` を直接構築することはできません。
> インスタンスは、`CSS.px()` などの[数値ファクトリー関数](/ja/docs/Web/API/CSS/factory_functions_static)、{{domxref("CSSNumericValue.parse_static", "parse()")}}、またはスタイルの読み取りによって作成され、常に以下に示すサブタイプのいずれかになります。

{{InheritanceDiagram}}

## インスタンスプロパティ

なし。

## 静的メソッド

- {{domxref("CSSNumericValue.parse_static", "CSSNumericValue.parse()")}}
  - : `"42px"` などの CSS 文字列から `CSSNumericValue` を作成します。

## インスタンスメソッド

- {{domxref("CSSNumericValue.add()")}}
  - : `CSSNumericValue` と指定された値の合計である新しい値を返します。
- {{domxref("CSSNumericValue.sub()")}}
  - : `CSSNumericValue` から指定された値を減算した新しい値を返します。
- {{domxref("CSSNumericValue.mul()")}}
  - : `CSSNumericValue` と指定された値を乗算した新しい値を返します。
- {{domxref("CSSNumericValue.div()")}}
  - : `CSSNumericValue` を指定された値で除算した新しい値を返します。
- {{domxref("CSSNumericValue.min()")}}
  - : `CSSNumericValue` と指定された値の中で最小の値を返します。単位がすべて異なる場合は {{domxref("CSSMathMin")}} を返します。
- {{domxref("CSSNumericValue.max()")}}
  - : `CSSNumericValue` と指定された値の中で最大の値を返します。単位がすべて異なる場合は {{domxref("CSSMathMax")}} を返します。
- {{domxref("CSSNumericValue.equals()")}}
  - : 渡されたすべての値が、同じ値と単位で記述された `CSSNumericValue` と等しい場合は `true` を、それ以外の場合は `false` を返します。
- {{domxref("CSSNumericValue.to()")}}
  - : `CSSNumericValue` を指定された単位の {{domxref("CSSUnitValue")}} に変換します。
- {{domxref("CSSNumericValue.toSum()")}}
  - : `CSSNumericValue` を指定された単位だけを使用する項からなる {{domxref("CSSMathSum")}} に変換します。単位が指定されていない場合は、可能な限り単純なそのような和になります。
- {{domxref("CSSNumericValue.type()")}}
  - : 長さや角度など、`CSSNumericValue` の型を表す `CSSNumericType` 辞書を返します。

## CSSNumericValue を基底にするインターフェイス

以下のインターフェイスは `CSSNumericValue` を継承します。

- {{domxref("CSSMathClamp")}}
- {{domxref("CSSMathInvert")}}
- {{domxref("CSSMathMax")}}
- {{domxref("CSSMathMin")}}
- {{domxref("CSSMathNegate")}}
- {{domxref("CSSMathProduct")}}
- {{domxref("CSSMathSum")}}
- {{domxref("CSSMathValue")}}
- {{domxref("CSSUnitValue")}}

## 例

### 数値の算術演算

次のコードは、[数値ファクトリー関数](/ja/docs/Web/API/CSS/factory_functions_static)で作成された数値を加算および乗算します。
結果を一つの単位で表せる場合、メソッドは {{domxref("CSSUnitValue")}} を返します。
そうでない場合は、項を個別に保持する {{domxref("CSSMathValue")}} サブタイプの一つを返します。

```js
const sameUnits = CSS.px(10).add(CSS.px(5));
console.log(sameUnits.constructor.name); // "CSSUnitValue"
console.log(sameUnits.toString()); // "15px"

const mixedUnits = CSS.px(10).add(CSS.percent(5));
console.log(mixedUnits.constructor.name); // "CSSMathSum"
console.log(mixedUnits.toString()); // "calc(10px + 5%)"

const doubled = CSS.px(10).mul(2);
console.log(doubled.toString()); // "20px"
```

### 算術演算でボックスを拡大

この例では、算術メソッドを使用して、ボタンがクリックされるたびにボックスを最大幅まで広げます。
例に関係しないログ出力コードは隠されています。

#### HTML

最初に、拡大するボックスとボックスを拡大するためのボタンを定義します。

```html
<div id="grow-box"></div>
<button id="grow-button">20px 拡大</button>
```

```html hidden
<pre id="log"></pre>
```

#### CSS

ボックスの初期幅は 100 ピクセルです。

```css
#grow-box {
  width: 100px;
  height: 50px;
  margin-bottom: 1rem;
  background-color: #6666dd;
}
```

```css hidden
#log {
  height: 120px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

#### JavaScript

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${logElement.innerText}${text}\n`;
  logElement.scrollTop = logElement.scrollHeight;
}
```

まず、ボックスとボタンを取得し、最大幅を `CSSUnitValue` として設定します。
次に {{domxref("Element.computedStyleMap", "computedStyleMap()")}} を使用してボックスの初期幅を取得し、幅と {{domxref("CSSNumericValue.type()", "type()")}} をログ出します。

```js
const growBox = document.getElementById("grow-box");
const growButton = document.getElementById("grow-button");
const maxWidth = CSS.px(300);

const startWidth = growBox.computedStyleMap().get("width");
log(`開始: ${startWidth}、型: ${JSON.stringify(startWidth.type())}`);
```

ボタンがクリックされるたびに、ハンドラーはボックスの現在の幅を読み取り、{{domxref("CSSNumericValue.add()", "add()")}} を使用して 20 ピクセルを加えます。
次に {{domxref("CSSNumericValue.min()", "min()")}} を使用して、新しい幅が `maxWidth` より大きくならないようにします。
すべての値が `px` 単位なので、各メソッドは単一の `CSSUnitValue` を返し、ハンドラーはそれをボックスの新しい幅として設定します。

```js
growButton.addEventListener("click", () => {
  const width = growBox.computedStyleMap().get("width");
  const newWidth = width.add(CSS.px(20)).min(maxWidth);
  growBox.attributeStyleMap.set("width", newWidth);
  log(`幅: ${newWidth}`);
});
```

#### 結果

ボタンをクリックしてボックスを拡大してください。
ログは最初にボックスの幅と型 `{"length":1}` を表示します。これは幅が長さであることを意味します。
クリックごとに新しい幅が表示され、ボックスは `300px` で拡大を停止します。

{{EmbedLiveSample("算術演算でボックスを拡大", 300, 250)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSImageValue")}}
- {{domxref("CSSKeywordValue")}}
- {{domxref("CSSTransformValue")}}
- {{domxref("CSSUnparsedValue")}}
