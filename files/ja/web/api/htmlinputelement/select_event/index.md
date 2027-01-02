---
title: "HTMLInputElement: select イベント"
short-title: select
slug: Web/API/HTMLInputElement/select_event
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("HTML DOM")}}

**`select`** は {{domxref("HTMLInputElement")}} インターフェイスのイベントで、選択範囲の拡張または方向がプログラムによって変更されたとき、またはユーザーがテキストを選択したときに発生します。

何も選択されておらず、ユーザーがキャレットを移動した場合は、このイベントは発生しません。その場合は、{{domxref("HTMLInputElement/selectionchange_event", "selectionchange")}} イベントのみが発生します。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用します。

```js-nolint
addEventListener("select", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#イベントハンドラープロパティの使用)に代入します。

```js-nolint
onselect = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 例

### 選択範囲をログ出力

```html
<input value="この要素のテキストの一部を選択してみてください。" />
<p id="log"></p>
```

```js
function logSelection(event) {
  const log = document.getElementById("log");
  const selection = event.target.value.substring(
    event.target.selectionStart,
    event.target.selectionEnd,
  );
  log.textContent = `選択中のテキスト: ${selection}`;
}

const input = document.querySelector("input");
input.addEventListener("select", logSelection);
```

{{EmbedLiveSample("Selection_logger")}}

### onselect イベントハンドラープロパティの使用

`onselect` プロパティを使用してイベントハンドラーを設定することもできます。ただし、この場合は既存の `onselect` リスナー（ある場合）が置き換えられる点に注意してください。

```js
input.onselect = logSelection;
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
