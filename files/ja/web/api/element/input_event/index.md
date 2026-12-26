---
title: "Element: input イベント"
short-title: input
slug: Web/API/Element/input_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("UI Events")}}

**`input`** イベントは、{{HTMLElement("input")}}、{{HTMLElement("select")}}、{{HTMLElement("textarea")}} の各要素の `value` が、テキストボックスへの入力やチェックボックスの選択など、ユーザーの操作を直接の結果として変更された際に発行されます。

このイベントは、 {{domxref("HTMLElement.contentEditable", "contenteditable")}} を有効にした要素、 {{domxref("Document.designMode", "designMode")}} を有効にしたすべての要素にも適用されます。 `contenteditable` や `designMode` の場合、イベントのターゲットは*編集ホスト*です。これらのプロパティが複数の要素に適用された場合、編集ホストは親が編集可能ではない直近の祖先要素になります。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("input", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
oninput = (event) => { }
```

## イベント型

{{domxref("InputEvent")}} です。{{domxref("UIEvent")}} を継承しています。

{{InheritanceDiagram("InputEvent")}}

> [!NOTE]
> {{htmlelement("textarea")}} およびテキスト入力を受け入れる {{htmlelement("input")}} 要素（`type=text`、`type=tel`など）では、インターフェイスは {{DOMxRef("InputEvent")}} です。それ以外の場合は、インターフェイスは {{DOMxRef("Event")}} です。

## 解説

`<input>` 要素が `type=checkbox` または `type=radio` 型である場合、ユーザーがコントロールの状態を切り替えると常に `input` イベントが発生するはずです。しかし、歴史的には常にそうとは限りませんでした。互換性を確認するか、これらの種類の要素では代わりに {{domxref("HTMLElement/change_event", "change")}} イベントを使用してください。

テキストコントロールでは、ユーザーが値を編集すると `input` イベントが発生します。これは、コントロールからフォーカスが外れるなど、値を確定したときにのみ発生する {{domxref("HTMLElement/change_event", "change")}} イベントとは異なります。

リストボックスとして表示される `<select>` 要素（例えば `<select size="3">`）では、マウスで選択肢を選択すると、マウスボタンをまだ押したままでも `value` が変更されることがあります。`input` イベントと `change` イベントは、中間の選択ごとに発生するのではなく、マウスボタンが放されるまで延期されます。ユーザーが別の選択肢へドラッグし、ボタンを放す前に元の選択肢へ戻した場合、ドラッグ中の選択変更が報告されることもあれば報告されないこともあります。ブラウザーによって動作は異なります。

一般に、自動入力を含め、ユーザーが開始した値の変更のみが `input` を発生させることが期待されています。コントロールの値の変更があっても、`input` イベントを発生させないものがあります。例えば次のものがあります。

- 要素の `value` や `<select>` 要素の `selectedIndex` への代入など、プログラムによる値の設定。
- `<select>` 要素から選択された `<option>` を削除するなど、コントロールの子要素を変更して値を変えること。
- range 入力欄の `min` または `max` を変更して、現在の値が新しい範囲外になるような、ブラウザーが値を調整する属性の変更。
- フォームのリセット。これは {{domxref("HTMLFormElement/reset_event", "reset")}} イベントのみを発生させます。
- 履歴ナビゲーション中の保存済みフォーム値のブラウザーによる復元。ブラウザーによって、値が復元されるコントロールは異なる場合があります。
- Chrome が、ユーザーが自動入力を使った後に Chrome からサインアウトした場合など、資格情報が利用できなくなったときに、編集されていない自動入力されたユーザー名とパスワードをクリアすること。

## 例

この例では、 {{HtmlElement("input")}} 要素の値が変化するたびに値をログ出力します。

### HTML

```html
<input placeholder="テキストを入力" name="name" />
<p id="values"></p>
```

### JavaScript

```js
const input = document.querySelector("input");
const log = document.getElementById("values");

input.addEventListener("input", updateValue);

function updateValue(e) {
  log.textContent = e.target.value;
}
```

### 結果

{{EmbedLiveSample("Examples")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 関連イベント:
  - {{domxref("Element/beforeinput_event", "beforeinput")}}
  - {{domxref("HTMLElement/change_event", "change")}}
  - {{domxref("HTMLInputElement/invalid_event", "invalid")}}
