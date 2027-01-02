---
title: "Element: touchcancel イベント"
short-title: touchcancel
slug: Web/API/Element/touchcancel_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("Touch Events")}}

`touchcancel` イベントは、1 つ以上のタッチポイントが実装固有の理由で中断されたときに発生します。

`touchcancel` イベントを引き起こす状況の例としては、次のようなものがあります。

- タッチ操作が取り消される可能性のあるハードウェアでイベントが発生したとき。例えば、アプリケーションスイッチャーインターフェイスや、モバイル端末の「ホーム」ボタンを使用してユーザーがアプリケーションを切り替えたときなど。
- タッチがアクティブな間、端末の画面の方向が変更されたとき。
- ブラウザーが、ユーザーが誤ってタッチ入力を始めたと判断したとき。例えば、ハードウェアがパームリジェクションに対応している場合や、スタイラスを使用している際にディスプレイに手が触れて誤ってイベントを開始してしまうことを防ぐときなど。
- {{cssxref("touch-action")}} プロパティによって、入力の継続が中断されたとき。
- ユーザーが同時に操作する指の数が多すぎると、ブラウザーは（ユーザーが画面にタッチしている最中でも）すべての既存のポインターに対してこのイベントを発行します。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("touchcancel", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
ontouchcancel = (event) => { }
```

## イベント型

{{domxref("TouchEvent")}} です。 {{domxref("Event")}} を継承しています。

{{InheritanceDiagram("TouchEvent")}}

## 例

サンプルコードは[タッチイベント](/ja/docs/Web/API/Touch_events)の専用のページにあります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
