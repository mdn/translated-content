---
title: "Element: afterscriptexecute イベント"
short-title: afterscriptexecute
slug: Web/API/Element/afterscriptexecute_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef}}{{Non-standard_header}}

> [!WARNING]
> このイベントは仕様の初期バージョンでの提案でした。頼りにしないでください。

**`afterscriptexecute`** イベントは、スクリプトの実行が完了した後に発行されます。

これは Gecko (Firefox) 固有のイベントです。

このイベントはキャンセルできません。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("afterscriptexecute", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onafterscriptexecute = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 仕様書

どの仕様書にも含まれていません。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`beforescriptexecute`](/ja/docs/Web/API/Element/beforescriptexecute_event) イベント
