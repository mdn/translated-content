---
title: "Element: beforescriptexecute イベント"
short-title: beforescriptexecute
slug: Web/API/Element/beforescriptexecute_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("DOM")}}{{Non-standard_header}}

> [!WARNING]
> このイベントは仕様の初期バージョンでの提案でした。頼りにしないでください。

**`beforescriptexecute`** イベントは、スクリプトが実行されようとしているときに発生します。このイベントをキャンセルすると、スクリプトの実行が阻止されます。

これは Gecko (Firefox) 固有のイベントです。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("beforescriptexecute", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onbeforescriptexecute = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 仕様書

どの仕様書にも含まれていません。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`afterscriptexecute`](/ja/docs/Web/API/Element/afterscriptexecute_event) イベント
