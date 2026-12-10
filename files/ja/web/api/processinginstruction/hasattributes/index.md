---
title: "ProcessingInstruction: hasAttributes() メソッド"
short-title: hasAttributes()
slug: Web/API/ProcessingInstruction/hasAttributes
l10n:
  sourceCommit: e316526e520d8163e9151dca8973eb777b5285e0
---

{{ApiRef("DOM")}}{{SeeCompatTable}}

**`hasAttributes()`** は {{domxref("ProcessingInstruction")}} インターフェイスのメソッドで、現在の処理命令に属性があるかどうかを示す論理値を返します。

## 構文

```js-nolint
hasAttributes()
```

### 引数

なし。

### 返値

論理値です。

## 例

### 基本的な使い方

```js
const pi = document.createProcessingInstruction("start", 'name="placeholder"');

const pi2 = document.createProcessingInstruction("start", "");

console.log(pi.hasAttributes());
console.log(pi2.hasAttributes());
// 出力結果:
// true
// false
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ProcessingInstruction.hasAttribute()")}}
- {{domxref("ProcessingInstruction.getAttribute()")}}
- {{domxref("ProcessingInstruction.getAttributeNames()")}}
- {{domxref("ProcessingInstruction.setAttribute()")}}
- {{domxref("ProcessingInstruction.removeAttribute()")}}
- {{domxref("ProcessingInstruction.toggleAttribute()")}}
