---
title: "HTMLFormElement: reset イベント"
short-title: reset
slug: Web/API/HTMLFormElement/reset_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("HTML DOM")}}

**`reset`** イベントは {{HTMLElement("form")}} がリセットされたときに発行されます。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("reset", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onreset = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 例

この例では、{{domxref("EventTarget.addEventListener()")}} を使用してフォームのリセットを待ち受けます。リセットされるたびに現在の {{domxref("Event.timeStamp")}} を記録します。

### HTML

```html
<form id="form">
  <label>テスト用チェックボックス: <input type="checkbox" /></label>
  <br /><br />
  <button type="reset">フォームをリセット</button>
</form>
<p id="log"></p>
```

### JavaScript

```js
const form = document.getElementById("form");
const log = document.getElementById("log");

function logReset(event) {
  log.textContent = `フォームがリセットされました。タイムスタンプ: ${event.timeStamp}`;
}

form.addEventListener("reset", logReset);
```

### 結果

{{EmbedLiveSample("Examples")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- HTML の {{HTMLElement("form")}} 要素
