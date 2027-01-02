---
title: "HTMLInputElement: select() メソッド"
short-title: select()
slug: Web/API/HTMLInputElement/select
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("HTML DOM")}}

**`select()`** は {{domxref("HTMLInputElement")}} インターフェイスのメソッドで、テキストフィールドを含む {{HTMLElement("input")}} 要素内のすべてのテキストを選択します。

`element.select()` を呼び出しても入力欄にフォーカスが移るとは限らないため、{{domxref("HTMLElement.focus()")}} と一緒に使用することがよくあります。

## 構文

```js-nolint
select()
```

### 引数

なし。

### 返値

なし ({{jsxref("undefined")}})。

## 例

この例のボタンをクリックすると、 `<input>` 要素内のすべてのテキストが選択されます。

### HTML

```html
<input type="text" id="text-box" size="20" value="Hello world!" />
<button>テキストを選択</button>
```

### JavaScript

```js
function selectText() {
  const input = document.getElementById("text-box");
  input.focus();
  input.select();
}

document.querySelector("button").addEventListener("click", selectText);
```

### 結果

{{EmbedLiveSample("Examples")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLInputElement")}}
- {{domxref("HTMLInputElement.setSelectionRange()")}}
