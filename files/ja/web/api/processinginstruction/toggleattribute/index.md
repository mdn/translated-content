---
title: "ProcessingInstruction: toggleAttribute() メソッド"
short-title: toggleAttribute()
slug: Web/API/ProcessingInstruction/toggleAttribute
l10n:
  sourceCommit: e316526e520d8163e9151dca8973eb777b5285e0
---

{{APIRef("DOM")}}{{SeeCompatTable}}

**`toggleAttribute()`** は {{domxref("ProcessingInstruction")}} インターフェイスのメソッドで、指定した処理命令の論理属性を切り替えます。属性があれば削除し、なければ追加します。

## 構文

```js-nolint
toggleAttribute(name)
toggleAttribute(name, force)
```

### 引数

- `name`
  - : 切り替える属性名を指定する文字列です。
- `force` {{optional_inline}}
  - : 論理値で、次のように動作します。
    - 省略した場合、属性があれば削除し、なければ追加します。
    - `true` に設定した場合、属性がなければ追加しますが、あっても削除しません。
    - `false` に設定した場合、属性があれば削除しますが、なくても追加しません。

### 返値

`toggleAttribute()` の実行後に属性が存在する場合は `true`、存在しない場合は `false` です。

### 例外

- `InvalidCharacterError` {{domxref("DOMException")}}
  - : 指定した属性名に、属性名として無効な文字が 1 文字以上含まれている場合に発生します。
    `name` は 1 文字以上である必要があり、ASCII ホワイトスペースや、ヌル文字、`/`、`>`（それぞれ U+0000、U+002F、U+003E）を含めることはできません。

## 例

### 基本的な使い方

```js
const pi = document.createProcessingInstruction("start", 'name=""');

pi.toggleAttribute("name");
pi.toggleAttribute("surname");
console.log(pi);
// 出力結果:
// <?start surname=""?>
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
- {{domxref("ProcessingInstruction.removeAttribute()")}}
