---
title: "ProcessingInstruction: hasAttribute() メソッド"
short-title: hasAttribute()
slug: Web/API/ProcessingInstruction/hasAttribute
l10n:
  sourceCommit: e316526e520d8163e9151dca8973eb777b5285e0
---

{{APIRef("DOM")}}{{SeeCompatTable}}

**`hasAttribute()`** は {{domxref("ProcessingInstruction")}} インターフェイスのメソッドで、指定した属性が処理命令にあるかどうかを示す論理値を返します。

## 構文

```js-nolint
hasAttribute(name)
```

### 引数

- `name`
  - : 属性名を表す文字列です。

### 返値

論理値です。

## 例

### 基本的な使い方

```js
const pi = document.createProcessingInstruction("start", 'name="placeholder"');

console.log(pi.hasAttribute("name"));
// 出力結果:
// true
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ProcessingInstruction.hasAttributes()")}}
- {{domxref("ProcessingInstruction.getAttribute()")}}
- {{domxref("ProcessingInstruction.getAttributeNames()")}}
- {{domxref("ProcessingInstruction.setAttribute()")}}
- {{domxref("ProcessingInstruction.removeAttribute()")}}
- {{domxref("ProcessingInstruction.toggleAttribute()")}}
