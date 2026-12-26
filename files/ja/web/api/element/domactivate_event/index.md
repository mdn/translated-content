---
title: "Element: DOMActivate イベント"
short-title: DOMActivate
slug: Web/API/Element/DOMActivate_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef}}

**`DOMActivate`** イベントは、要素がアクティブになったとき、例えば、マウスを使ったりキーを押したりしてそこに移動したときに発行されます。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("DOMActivate", (event) => { })
```

> [!NOTE]
> このイベントには `onDOMActivate` イベントハンドラープロパティがありません。

## イベント型

{{domxref("UIEvent")}} です。{{domxref("Event")}} を継承しています。

{{InheritanceDiagram("UIEvent")}}

## 例

この例では、{{HtmlElement("button")}} 要素の `DOMActivate` を待ち受け、その {{domxref("UIEvent/detail", "detail")}} を表示します。

### HTML

```html
<button>クリック</button>
```

### JavaScript

```js
const button = document.querySelector("button");

button.addEventListener("DOMActivate", (event) => {
  button.textContent = `クリック回数: ${event.detail}`;
});
```

### 結果

`DOMActivate` イベントの `detail` はブラウザー固有の動作をする場合があります。常に `0` の場合もあれば、{{domxref("Element/click_event", "click")}} イベントの `detail` と同様に連続クリック回数を示す場合もあります。

{{EmbedLiveSample("Examples")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("UIEvent")}}
- {{domxref("Element/click_event", "click")}}
