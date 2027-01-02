---
title: "HTMLInputElement: selectionStart プロパティ"
short-title: selectionStart
slug: Web/API/HTMLInputElement/selectionStart
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("HTML DOM")}}

**`selectionStart`** は {{domxref("HTMLInputElement")}} インターフェイスのプロパティで、{{HTMLElement("input")}} 要素内の現在のテキスト選択範囲の開始位置を指定します。

## 値

ゼロを基点とする、最初に選択された文字のインデックスを表す非負の数値です。何も選択されていない場合、`selectionStart` と {{domxref("HTMLInputElement.selectionEnd", "selectionEnd")}} の両方の値は、`<input>` 要素内のカーソル（キャレット）の位置になります。

`selectionStart` を現在の `selectionEnd` より大きい値に設定すると、両方のプロパティが新しい値になります。入力値の長さを超える値は、入力値の末尾として扱われます。`selectionStart` を新しい値に設定すると、{{domxref("HTMLInputElement.selectionchange_event", "selectionchange")}} イベントと {{domxref("HTMLInputElement.select_event", "select")}} イベントが発生します。

`<input>` にフォーカスがなくてもプロパティの値を取得または設定できます。ただし、{{cssxref("::selection")}} 擬似要素が選択されたテキストに一致するには、要素にフォーカスが必要です。

`selectionStart` プロパティは、`text`、`search`、`url`、`tel`、`password` 型の入力要素にのみ適用されます。他の入力型では、プロパティを読み取ると `null` を返し、設定すると `InvalidStateError` {{domxref("DOMException")}} が発生します。

## 例

### 基本的な使い方

この例では、選択したテキストとその開始位置および終了位置を報告します。入力欄でテキストを選択し、ボタンをクリックしてください。

### HTML

```html
<label for="text-box">テキストを選択してください:</label>
<input id="text-box" type="text" value="The quick brown fox." />
<button id="show-selection" type="button">選択範囲を表示</button>
<p id="output">選択範囲はまだ報告されていません。</p>
```

### JavaScript

```js
const textBox = document.querySelector("#text-box");
const output = document.querySelector("#output");

document.querySelector("#show-selection").addEventListener("click", () => {
  const start = textBox.selectionStart;
  const end = textBox.selectionEnd;
  const selectedText = textBox.value.substring(start, end);

  output.textContent = `選択中のテキスト: "${selectedText}" (開始: ${start}、終了: ${end})`;
});
```

### 結果

{{EmbedLiveSample("Examples")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTMLElement("input")}}
- {{domxref("HTMLInputElement")}}
- {{domxref("HTMLInputElement.selectionEnd")}}
- {{domxref("HTMLInputElement.selectionDirection")}}
- {{domxref("HTMLInputElement.selectionchange_event", "selectionchange")}} イベント
- {{domxref("HTMLInputElement.select()")}}
- {{domxref("HTMLInputElement.setSelectionRange()")}}
- {{domxref("HTMLInputElement.setRangeText()")}}
- {{domxref("HTMLTextAreaElement.selectionStart")}}
- {{domxref("Selection")}}
- {{cssxref("::selection")}} 擬似要素
