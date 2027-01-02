---
title: "ProcessingInstruction: setAttribute() メソッド"
short-title: setAttribute()
slug: Web/API/ProcessingInstruction/setAttribute
l10n:
  sourceCommit: e316526e520d8163e9151dca8973eb777b5285e0
---

{{APIRef("DOM")}}{{SeeCompatTable}}

**`setAttribute()`** は {{domxref("ProcessingInstruction")}} インターフェイスのメソッドで、処理命令の属性値を設定します。
属性がすでにある場合は値を更新し、ない場合は指定した名前と値で新しい属性を追加します。

## 構文

```js-nolint
setAttribute(qualifiedName, value)
```

### 引数

- `qualifiedName`
  - : 値を設定する属性の修飾名を含む文字列です。

    修飾名の形式は `prefix:localName` または `localName` で、各部分は次のとおりです。
    - `prefix` {{optional_inline}}
      - : {{DOMxRef("Attr.prefix")}} プロパティが返す、名前空間の短い別名です。
    - `localName`
      - : {{DOMxRef("Attr.localName")}} プロパティが返す属性のローカル名です。

- `value`
  - : 属性に設定する値を含む文字列です。

    指定した値が文字列以外の場合は、自動的に文字列に変換されます。

    論理属性では、慣例として `value` に空文字列 (`""`) または属性名を設定します。前後に空白を含めないでください。

### 返値

なし ({{jsxref("undefined")}})。

### 例外

- `InvalidCharacterError` {{domxref("DOMException")}}
  - : [`prefix`](#prefix) または [`localName`](#localname) が無効な場合に発生します。
    - `prefix` は 1 文字以上である必要があり、ASCII ホワイトスペースや、ヌル文字、`/`、`>`（それぞれ U+0000、U+002F、U+003E）を含めることはできません。
    - `localName` は 1 文字以上である必要があり、ASCII ホワイトスペースや、ヌル文字、`/`、`>`（それぞれ U+0000、U+002F、U+003E）を含めることはできません。

## 解説

**`setAttribute()`** は、指定した処理命令の属性値を設定します。
属性がすでにある場合は値を更新し、ない場合は指定した名前と値で新しい属性を追加します。

`disabled` などの論理属性には、任意の値を指定できます。
値が何であっても、属性があればその値は `true` と見なされます。
慣例として、論理属性を有効にするには、その属性名または空文字列 (`""`) を値として設定します。
論理属性がない場合、その値は `false` です。論理属性を有効にした効果を取り消すには、{{domxref("ProcessingInstruction.removeAttribute()")}} を呼び出す必要があります。

属性の現在の値を取得するには {{domxref("ProcessingInstruction.getAttribute", "getAttribute()")}} を使用し、属性を削除するには {{domxref("ProcessingInstruction.removeAttribute", "removeAttribute()")}} を呼び出してください。

## 例

### 基本的な使い方

```js
const pi = document.createProcessingInstruction("start", 'name="placeholder"');

pi.setAttribute("name", "new text");
console.log(pi);
// 出力結果:
// <?start name="new text"?>
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ProcessingInstruction.hasAttribute()")}}
- {{domxref("ProcessingInstruction.hasAttributes()")}}
- {{domxref("ProcessingInstruction.getAttribute()")}}
- {{domxref("ProcessingInstruction.getAttributeNames()")}}
- {{domxref("ProcessingInstruction.removeAttribute()")}}
- {{domxref("ProcessingInstruction.toggleAttribute()")}}
