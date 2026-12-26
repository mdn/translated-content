---
title: "Event: preventDefault() メソッド"
short-title: preventDefault()
slug: Web/API/Event/preventDefault
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

{{APIRef("DOM")}}{{AvailableInWorkers}}

**`preventDefault()`** は {{domxref("Event")}} インターフェイスのメソッドで、{{Glossary("user agent", "ユーザーエージェント")}}にイベントが明示的に処理されているため、ページのスクロール、リンクの移動、テキストの貼り付けなどのデフォルトのアクションを実行すべきではないことを伝えます。

このイベントは通常どおり伝播し続けます。
ただし、イベントリスナーの 1 つが {{domxref("Event.stopPropagation", "stopPropagation()")}} または {{domxref("Event.stopImmediatePropagation", "stopImmediatePropagation()")}} を呼び出した場合はその限りではありません。
いずれのメソッドも伝播を直ちに終了します。

後述のとおり、{{domxref("EventTarget.dispatchEvent()")}} などによってディスパッチされたキャンセル不可能なイベントに対して、`cancelable: true` を指定せずに **`preventDefault()`** を呼び出しても効果はありません。

パッシブリスナーが `preventDefault()` を呼び出した場合、何も起こらず、コンソールに警告が表示される場合があります。

> [!NOTE]
> `preventDefault()` を使用してデフォルトのアクションをブロックするよりも良い代替方法があるか探してください。例えば、フォームコントロールの操作を防ぐには `disabled` または `readonly` 属性を使用し、無効な入力を拒否するには [HTML の制約検証](/ja/docs/Web/HTML/Guides/Constraint_validation)を使用し、スクロールを防ぐには {{cssxref("overflow")}} プロパティを使用できます。

## 構文

```js-nolint
preventDefault()
```

### 引数

なし。

### 返値

なし（{{jsxref("undefined")}}）。

## 例

### デフォルトのクリック処理のブロック

チェックボックスのクリック時、デフォルトの動作ではチェックボックスが切り替わります。このデフォルトの動作を止める方法を以下に示します。

#### HTML

```html
<p>チェックボックスコントロールをクリックしてください。</p>

<form>
  <label for="id-checkbox">チェックボックス:</label>
  <input type="checkbox" id="id-checkbox" />
</form>

<div id="output-box"></div>
```

#### JavaScript

```js
const checkbox = document.querySelector("#id-checkbox");

checkbox.addEventListener("click", checkboxClick);

function checkboxClick(event) {
  const warn = "preventDefault() はこのチェックを妨害します。\n";
  document.getElementById("output-box").innerText += warn;
  event.preventDefault();
}
```

#### 結果

{{EmbedLiveSample("Blocking_default_click_handling")}}

## メモ

イベントフローのいずれかの段階で `preventDefault()` を呼び出すと、イベントがキャンセルされます。
つまり、イベントの結果として実装が通常行うデフォルトのアクションは発生しなくなります。

{{domxref("Event.cancelable")}} を使用すると、イベントがキャンセル可能かどうかを確認できます。
キャンセル不可能なイベントに対して `preventDefault()` を呼び出しても効果はありません。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
