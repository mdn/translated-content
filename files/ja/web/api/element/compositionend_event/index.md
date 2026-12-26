---
title: "Element: compositionend イベント"
short-title: compositionend
slug: Web/API/Element/compositionend_event
l10n:
  sourceCommit: aa4d6053d745c3a81d5063da5bf0af388a9fa91c
---

{{APIRef("UI Events")}}

**`compositionend`** イベントは、 {{glossary("input method editor", "IME")}} などのテキスト編集システムが現在の編集セッションを完了またはキャンセルした時に発生します。

例えば、このイベントは、ユーザーが [ピン音](https://ja.wikipedia.org/wiki/ピン音) の{{glossary("Input Method Editor", "インプットメソッドエディター")}}を使用して漢字の入力を完了した後に発生します。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("compositionend", (event) => { })
```

> [!NOTE]
> このイベントには `oncompositionend` イベントハンドラープロパティがありません。

## イベント型

{{domxref("CompositionEvent")}} です。{{domxref("UIEvent")}} および {{domxref("Event")}} を継承しています。

{{InheritanceDiagram("CompositionEvent")}}

## 例

```js
const inputElement = document.querySelector('input[type="text"]');

inputElement.addEventListener("compositionend", (event) => {
  console.log(`生成された文字: ${event.data}`);
});
```

### 実行例

#### HTML

```html
<div class="control">
  <p>最初にボックスを選択して、IME を開いてください。</p>
  <ul>
    <li>macOS では <kbd>option</kbd> + <kbd>`</kbd> を押してください。</li>
    <li>Windows では <kbd>windows</kbd> + <kbd>.</kbd> を押してください。</li>
  </ul>
  <label for="example">入力例</label>
  <input type="text" id="example" name="example" />
</div>

<div class="event-log">
  <label for="eventLog">イベントログ:</label>
  <textarea
    readonly
    class="event-log-contents"
    rows="8"
    cols="25"
    id="eventLog"></textarea>
  <button class="clear-log">Clear</button>
</div>
```

```css hidden
body {
  padding: 0.2rem;
  display: grid;
  grid-template-areas: "control log";
}

.control {
  grid-area: control;
}

.event-log {
  grid-area: log;
}

.event-log-contents {
  resize: none;
}

label,
button {
  display: block;
}

input[type="text"] {
  margin: 0.5rem 0;
}

kbd {
  border-radius: 3px;
  padding: 1px 2px 0;
  border: 1px solid black;
}
```

#### JS

```js
const inputElement = document.querySelector('input[type="text"]');
const log = document.querySelector(".event-log-contents");
const clearLog = document.querySelector(".clear-log");

clearLog.addEventListener("click", () => {
  log.textContent = "";
});

function handleEvent(event) {
  log.textContent += `${event.type}: ${event.data}\n`;
}

inputElement.addEventListener("compositionstart", handleEvent);
inputElement.addEventListener("compositionupdate", handleEvent);
inputElement.addEventListener("compositionend", handleEvent);
```

#### 結果

{{ EmbedLiveSample('Live_example', '100%', '180px') }}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 関連イベント: {{domxref("Element/compositionstart_event", "compositionstart")}}, {{domxref("Element/compositionupdate_event", "compositionupdate")}}。
