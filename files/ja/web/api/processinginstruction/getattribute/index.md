---
title: "ProcessingInstruction: getAttribute() メソッド"
short-title: getAttribute()
slug: Web/API/ProcessingInstruction/getAttribute
l10n:
  sourceCommit: e316526e520d8163e9151dca8973eb777b5285e0
---

{{APIRef("DOM")}}{{SeeCompatTable}}

**`getAttribute()`** は {{domxref("ProcessingInstruction")}} インターフェイスのメソッドで、処理命令の指定した属性の値を返します。

指定した属性が存在しない場合、返値は `null` になります。

## 構文

```js-nolint
getAttribute(attributeName)
```

### 引数

- `attributeName`
  - : 値を取得する属性の名前です。

### 返値

属性が存在する場合は `attributeName` の値を含む文字列です。存在しない場合は `null` です。

## 解説

### 大文字と小文字の区別

処理命令の引数では、大文字と小文字が区別されます。

### 属性値内の文字参照のデコード

HTML の[文字参照](/ja/docs/Glossary/Character_reference)（例: `&lt;`、`&amp;`、`&#x3C;`）は、属性の元のマークアップに含まれている場合、文書の構文解析時に HTML パーサーによってデコードされます。そのため、`getAttribute()` はソースではなくデコード後の値を返します。

例えば、次のようになります。

```js
const pi = document.createProcessingInstruction(
  "start",
  'data-payload="&lt;b&gt;hi&lt;/b&gt;"',
);

pi.getAttribute("data-payload");
// <b>hi</b>
```

## 例

### 基本的な使い方

```js
const pi = document.createProcessingInstruction("start", 'name="placeholder"');

console.log(pi.getAttribute("name"));
// 出力結果:
// "placeholder"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ProcessingInstruction.hasAttribute()")}}
- {{domxref("ProcessingInstruction.hasAttributes()")}}
- {{domxref("ProcessingInstruction.getAttributeNames()")}}
- {{domxref("ProcessingInstruction.setAttribute()")}}
- {{domxref("ProcessingInstruction.removeAttribute()")}}
- {{domxref("ProcessingInstruction.toggleAttribute()")}}
