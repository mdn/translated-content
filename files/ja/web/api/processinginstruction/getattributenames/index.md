---
title: "ProcessingInstruction: getAttributeNames() メソッド"
short-title: getAttributeNames()
slug: Web/API/ProcessingInstruction/getAttributeNames
l10n:
  sourceCommit: e316526e520d8163e9151dca8973eb777b5285e0
---

{{APIRef("DOM")}}{{SeeCompatTable}}

**`getAttributeNames()`** は {{domxref("ProcessingInstruction")}} インターフェイスのメソッドで、処理命令の属性名を文字列の {{jsxref("Array")}} として返します。処理命令に属性がない場合は、空の配列を返します。

## 構文

```js-nolint
getAttributeNames()
```

### 引数

なし。

### 返値

文字列を格納した {{jsxref("Array")}} です。

## 解説

`getAttributeNames()` と {{domxref("ProcessingInstruction.getAttribute","getAttribute()")}} を併用する方法は、`ProcessingInstruction.data` にアクセスするよりもメモリー効率がよく、高速です。

**`getAttributeNames()`** が返す名前は、修飾属性名です。つまり、名前空間接頭辞を持つ属性は、実際の名前空間ではなく、その名前空間接頭辞、コロン、属性名の順で返されます（例: **`xlink:href`**）。名前空間接頭辞を持たない属性は、名前がそのまま返されます（例: **`href`**）。

## 例

### 基本的な使い方

```js
const pi = document.createProcessingInstruction(
  "start",
  'name="placeholder" more="info"',
);

console.log(pi.getAttributeNames());
// 出力結果:
// ['name', 'more']

// 処理命令の属性を反復処理
for (const name of pi.getAttributeNames()) {
  const value = pi.getAttribute(name);
  console.log(name, value);
}
// 出力結果:
// name placeholder
// more info
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ProcessingInstruction.hasAttribute()")}}
- {{domxref("ProcessingInstruction.hasAttributes()")}}
- {{domxref("ProcessingInstruction.getAttribute()")}}
- {{domxref("ProcessingInstruction.setAttribute()")}}
- {{domxref("ProcessingInstruction.removeAttribute()")}}
- {{domxref("ProcessingInstruction.toggleAttribute()")}}
