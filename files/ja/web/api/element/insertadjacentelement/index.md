---
title: "Element: insertAdjacentElement() メソッド"
short-title: insertAdjacentElement()
slug: Web/API/Element/insertAdjacentElement
l10n:
  sourceCommit: 3e543cdfe8dddfb4774a64bf3decdcbab42a4111
---

{{APIRef("DOM")}}

**`insertAdjacentElement()`** は {{domxref("Element")}} インターフェイスのメソッドで、呼び出された要素から相対的に指定された位置に、指定された要素ノードを挿入します。

## 構文

```js-nolint
insertAdjacentElement(position, element)
```

### 引数

- `position`
  - : 文字列で、 `targetElement` の相対位置を表します。以下の何れかの文字列と一致する必要があります（大文字小文字の区別なし）。
    - `'beforebegin'`: `targetElement` 自体の前。
    - `'afterbegin'`: `targetElement` の直下、最初の子の前。
    - `'beforeend'`: `targetElement` の直下、最後の子の後。
    - `'afterend'`: `targetElement` 自体の後。

- `element`
  - : ツリーに挿入する要素です。

### 返値

挿入された要素です。挿入に失敗した場合は `null` になります。

### 例外

- `SyntaxError` {{domxref("DOMException")}}
  - : 指定された `position` が認識できない値である場合に発生します。
- {{jsxref("TypeError")}}
  - : 指定された `element` が有効な要素でない場合に発生します。

### position の名前の視覚化

```html
<!-- beforebegin -->
<p>
  <!-- afterbegin -->
  foo
  <!-- beforeend -->
</p>
<!-- afterend -->
```

> [!NOTE]
> `beforebegin` および `afterend` の位置は、そのノードがツリー内にあり、親が要素である場合のみ動作します。

## 例

### 前後への挿入

この例には、一列に並んだ正方形のボックスがあります。ボックスをクリックすると選択され、選択されたことが分かるように異なる境界線が表示されます。

ボックスが選択されているときに「前に挿入」または「後に挿入」ボタンを押すと、コードが新しいボックスを作成し、ランダムな色を指定して、選択されたボックスの前または後に挿入します。

#### HTML

```html
<p>
  色付きのボックスをクリックして選択し、下の最初の2つのボタンを使用して、選択範囲の前後に要素を挿入してください。
</p>

<section>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</section>

<button class="before">前に挿入</button>
<button class="after">後に挿入</button>
<button class="reset">デモをリセット</button>
```

#### CSS

```css
div {
  width: 50px;
  height: 50px;
  margin: 3px;
  border: 3px solid black;
  display: inline-block;
  background-color: red;
}

.selected {
  border-color: aqua;
}
```

#### JavaScript

```js
let selectedElem;

// 新しい要素を選択
function selectElement(newSelection) {
  if (selectedElem !== newSelection) {
    if (selectedElem) {
      selectedElem.classList.remove("selected");
    }
    selectedElem = newSelection;
    newSelection.classList.add("selected");
  }
}

// クリックされた要素を選択するクリックハンドラーを追加
const initElems = Array.from(document.querySelectorAll("section div"));
for (const initElem of initElems) {
  initElem.addEventListener("click", (e) => selectElement(e.target));
}

// 選択された要素の前後に新しい要素を挿入する
// beforeBtn と afterBtn のクリックハンドラーを追加
const beforeBtn = document.querySelector(".before");
const afterBtn = document.querySelector(".after");
beforeBtn.addEventListener("click", () => insertNewElement("beforebegin"));
afterBtn.addEventListener("click", () => insertNewElement("afterend"));

function insertNewElement(position) {
  function random() {
    return Math.floor(Math.random() * 255);
  }

  if (!selectedElem) {
    return;
  }

  const newElement = document.createElement("div");
  const randomColor = `rgb(${random(255)} ${random(255)} ${random(255)})`;
  newElement.style.backgroundColor = randomColor;
  newElement.addEventListener("click", (e) => selectElement(e.target));

  selectedElem.insertAdjacentElement(position, newElement);
}

// デモをリセット
const resetBtn = document.querySelector(".reset");
resetBtn.addEventListener("click", () => window.location.reload(true));
```

#### 結果

{{embedlivesample("前後への挿入", "", "200")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Element.insertAdjacentHTML()")}}
- {{domxref("Element.insertAdjacentText()")}}
- {{domxref("Node.insertBefore()")}} (`beforebegin` と同様で、異なる引数)
- {{domxref("Node.appendChild()")}} (`beforeend` と同様の効果)
