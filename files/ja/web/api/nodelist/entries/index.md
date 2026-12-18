---
title: "NodeList: entries() メソッド"
short-title: entries()
slug: Web/API/NodeList/entries
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

{{APIRef("DOM")}}

**`NodeList.entries()`** メソッドは、オブジェクト内にあるすべてのキーと値のペアを走査することができる{{jsxref("Iteration_protocols",'イテレーター')}}を返します。値は {{domxref("Node")}} オブジェクトです。

## 構文

```js-nolint
entries()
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

// for...of を使用
for (const entry of list.entries()) {
  console.log(entry);
}
```

結果は次のようになります。

```plain
Array [ 0, <p> ]
Array [ 1, #text "hey" ]
Array [ 2, <span> ]
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`NodeList.prototype.entries` のポリフィル (`core-js`)](https://core-js.io/docs/features/web-standards/iterable-dom-collections)<sup>(英語)</sup>
- {{domxref("Node")}}
- {{domxref("NodeList")}}
