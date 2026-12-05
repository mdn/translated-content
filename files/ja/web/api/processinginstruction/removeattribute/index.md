---
title: "ProcessingInstruction: removeAttribute() メソッド"
short-title: removeAttribute()
slug: Web/API/ProcessingInstruction/removeAttribute
l10n:
  sourceCommit: e316526e520d8163e9151dca8973eb777b5285e0
---

{{ APIRef("DOM") }}{{SeeCompatTable}}

**`removeAttribute()`** は {{domxref("ProcessingInstruction")}} インターフェイスのメソッドで、処理命令から指定した名前の属性を削除します。

## 構文

```js-nolint
removeAttribute(attrName)
```

### 引数

- `attrName`
  - : 処理命令から削除する属性名を指定する文字列です。指定した属性が存在しない場合、`removeAttribute()` はエラーを発生させずに終了します。

### 返値

なし ({{jsxref("undefined")}})。

## 使用上の注意

属性値を `null` に設定するのではなく（直接、または {{domxref("ProcessingInstruction.setAttribute", "setAttribute()")}} を使用して）、`removeAttribute()` を使用してください。多くの属性は、値を `null` に設定すると期待どおりに動作しません。

## 例

### 基本的な使い方

```js
const pi = document.createProcessingInstruction("start", 'name="placeholder"');

pi.removeAttribute("name");
console.log(pi);
// 出力結果:
// <?start?>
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
- {{domxref("ProcessingInstruction.setAttribute()")}}
- {{domxref("ProcessingInstruction.toggleAttribute()")}}
