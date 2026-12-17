---
title: "NodeList: values() メソッド"
short-title: values()
slug: Web/API/NodeList/values
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

{{APIRef("DOM")}}

**`NodeList.values()`** メソッドは、このオブジェクトに含まれるすべての値を走査することができる{{jsxref("Iteration_protocols",'イテレーター')}}を返します。
値は {{domxref("Node")}} です。

## 構文

```js-nolint
values()
```

### 引数

なし。

## 返値

{{jsxref("Iteration_protocols","イテレーター")}}を返します。

## 例

```js
const node = document.createElement("div");
const kid1 = document.createElement("p");
const kid2 = document.createTextNode("hey");
const kid3 = document.createElement("span");

node.appendChild(kid1);
node.appendChild(kid2);
node.appendChild(kid3);

const list = node.childNodes;

// for...of の使用
for (const value of list.values()) {
  console.log(value);
}
```

結果は次の通りです。

```plain
<p>
#text "hey"
<span>
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`NodeList.prototype.values` のポリフィル (`core-js`)](https://core-js.io/docs/features/web-standards/iterable-dom-collections)<sup>(英語)</sup>
- {{domxref("Node")}}
- {{domxref("NodeList")}}
