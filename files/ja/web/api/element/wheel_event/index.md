---
title: "Element: wheel イベント"
short-title: wheel
slug: Web/API/Element/wheel_event
l10n:
  sourceCommit: e1b44d1e4197102da109a563f343cf41ef06ca7c
---

{{APIRef("UI Events")}}

**`wheel`** イベントは、ユーザーがポインティングデバイス（通常はマウス）のホイールボタンを回転させたときに発行されます。トラックパッドやマウスボールなど、ホイール操作をシミュレートする関連機器でも使用されます。

このイベントは標準外、非推奨の {{domxref("Element/mousewheel_event", "mousewheel")}} イベントを置き換えるものです。

`wheel` イベントと {{domxref("Element/scroll_event", "scroll")}} イベントを混同しないでください。

- `wheel` イベントは、必ずしも `scroll` イベントを送信するわけではありません。例えば、要素がまったくスクロールできない場合もあります。ホイールやトラックパッドを使用したズーム操作も、 `wheel` イベントを送信します ({{domxref("MouseEvent/ctrlKey", "ctrlKey")}} は `true` に設定されています)。
- `scroll` イベントは、必ずしも `wheel` イベントによって引き起こされるわけではありません。要素は、キーボードやスクロールバーのドラッグ、JavaScript を使用することでもスクロールすることができます。
- `wheel` イベントの `delta*` 値は必ずしもコンテンツのスクロール方向を反映しているとは限りません。

したがって、スクロールの方向を取得するために、 `wheel` イベントの `delta*` プロパティに頼らないようにしてください。代わりに、 `scroll` イベント内のターゲットの {{domxref("Element.scrollLeft", "scrollLeft")}} や {{domxref("Element.scrollTop", "scrollTop")}} の値の変化を検出するようにしてください。

`wheel` イベントはキャンセル可能です。一部のブラウザーでは、シーケンスの最初の `wheel` イベントだけがキャンセル可能で、後続のイベントはキャンセル不可能です。イベントがキャンセルされた場合、スクロールやズームは実行されません。このため、実際にコンテンツのスクロールを実行する前に、ブラウザーがすべてのホイールイベントの処理を待機する必要が生じ、パフォーマンス上の問題が発生する可能性があります。これを回避するには、 `passive: true` を設定して {{domxref("EventTarget.addEventListener", "addEventListener()")}} を呼び出します。こうすると、ブラウザーがキャンセル不可能な `wheel` イベントを生成する可能性があります。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("wheel", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onwheel = (event) => { }
```

## イベント型

{{domxref("WheelEvent")}} です。 {{domxref("MouseEvent")}}、{{domxref("UIEvent")}}、{{domxref("Event")}} を継承しています。

{{InheritanceDiagram("WheelEvent")}}

## 例

### ホイールで要素を拡大縮小

この例は、マウス（またはその他のポインティングデバイス）のホイールを使用して要素を拡大縮小する方法を示します。`onwheel` イベントハンドラープロパティを使用します（ただし、これは既存の `onwheel` リスナーを置き換える点に注意してください）。

```html
<div>マウスホイールで拡大縮小してください。</div>
```

```css
body {
  min-height: 100vh;
  margin: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

div {
  width: 105px;
  height: 105px;
  background: #ccddff;
  padding: 5px;
}
```

```js
let scale = 1;
const el = document.querySelector("div");

function zoom(event) {
  event.preventDefault();

  scale += event.deltaY * -0.01;

  // Restrict scale
  scale = Math.min(Math.max(0.125, scale), 4);

  // Apply scale transform
  el.style.transform = `scale(${scale})`;
}

el.onwheel = zoom;
```

{{EmbedLiveSample("Scaling_an_element_via_the_wheel", 700, 300)}}

### addEventListener() を使用

イベントハンドラーは {{domxref("EventTarget/addEventListener", "addEventListener()")}} メソッドを使用して設定することもできます。

```js
el.addEventListener("wheel", zoom, { passive: false });
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("WheelEvent")}}
