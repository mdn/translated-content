---
title: "HTMLInputElement: setSelectionRange() メソッド"
short-title: setSelectionRange()
slug: Web/API/HTMLInputElement/setSelectionRange
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("HTML DOM")}}

**`setSelectionRange()`** は {{domxref("HTMLInputElement")}} インターフェイスのメソッドで、{{HTMLElement("input")}} 要素内の現在のテキスト選択範囲の先頭位置と末尾位置を設定します。選択状態はすぐに更新されますが、要素にフォーカスがある場合にのみ視覚的なハイライトが表示されます。

このメソッドは、{{domxref("HTMLInputElement.selectionStart")}}、{{domxref("HTMLInputElement.selectionEnd")}}、{{domxref("HTMLInputElement.selectionDirection")}} の各プロパティを 1 回の呼び出しで更新します。入力要素のテキストを**すべて**選択する場合は、代わりに [`select()`](/ja/docs/Web/API/HTMLInputElement/select) メソッドを使用できます。

入力要素の選択範囲は、文字の範囲かキャレット（何も選択されていない場合）のいずれかです。そのため、`selectionStart` と `selectionEnd` を同じ値に設定すると、キャレットをテキストフィールド内の特定の位置に移動できます。

## 構文

```js-nolint
setSelectionRange(selectionStart, selectionEnd)
setSelectionRange(selectionStart, selectionEnd, selectionDirection)
```

### 引数

- `selectionStart`
  - : 選択する最初の文字のゼロから始まるインデックスです。要素の値の長さを超えるインデックスは、値の末尾を指すものとして扱われます。{{domxref("HTMLInputElement/selectionStart", "selectionStart")}} プロパティを参照してください。
- `selectionEnd`
  - : 選択した最後の文字の次の文字のゼロから始まるインデックスです。要素の値の長さを超えるインデックスは、値の末尾を指すものとして扱われます。`selectionEnd` が `selectionStart` より小さい場合、両方とも `selectionEnd` の値として扱われます。{{domxref("HTMLInputElement/selectionEnd", "selectionEnd")}} プロパティを参照してください。
- `selectionDirection` {{optional_inline}}
  - : 選択が行われたと見なされる方向を示す文字列です。{{domxref("HTMLInputElement/selectionDirection", "selectionDirection")}} プロパティを参照してください。取りうる値は次の通りです。
    - `"forward"`
    - `"backward"`
    - `"none"` 選択方向が不明または無関係な場合です。デフォルト値です。

### 返値

なし ({{jsxref("undefined")}})。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : 要素が次の入力型のいずれでもない場合に発生します。[`password`](/ja/docs/Web/HTML/Reference/Elements/input/password)、[`search`](/ja/docs/Web/HTML/Reference/Elements/input/search)、[`tel`](/ja/docs/Web/HTML/Reference/Elements/input/tel)、[`text`](/ja/docs/Web/HTML/Reference/Elements/input/text)、[`url`](/ja/docs/Web/HTML/Reference/Elements/input/url)。

## 例

### テキストを選択

この例では、ボタンをクリックするとテキストボックス内の 3 番目、4 番目、5 番目の文字（"Mozilla" の "zil"）が選択されます。

#### HTML

```html
<input type="text" id="text-box" size="20" value="Mozilla" />
<button>テキストを選択</button>
```

#### JavaScript

```js
function selectText() {
  const input = document.getElementById("text-box");
  input.focus();
  input.setSelectionRange(2, 5);
}

document.querySelector("button").addEventListener("click", selectText);
```

#### 結果

{{EmbedLiveSample("Selecting text")}}

### キャレットを移動

`selectionStart` と `selectionEnd` に同じ値を指定すると、テキストを選択せずにキャレットを移動できます。位置を選択してボタンをクリックし、キャレットを移動します。位置 `0` は最初の文字の前、位置 `7` は最後の文字の後です。

#### HTML

```html
<input type="text" id="caret-box" size="20" value="Mozilla" />
<label>
  位置
  <input type="number" id="caret-position" min="0" max="7" value="2" />
</label>
<button>キャレットを移動</button>
```

#### JavaScript

```js
const input = document.getElementById("caret-box");
const position = document.getElementById("caret-position");

document.querySelector("button").addEventListener("click", () => {
  const index = position.valueAsNumber;
  input.focus();
  input.setSelectionRange(index, index);
});
```

#### 結果

{{EmbedLiveSample("Moving the caret")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTMLElement("input")}}
- {{HTMLElement("textarea")}}
- {{domxref("HTMLInputElement")}}
- {{domxref("Selection")}}
