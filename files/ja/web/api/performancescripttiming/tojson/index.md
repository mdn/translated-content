---
title: "PerformanceScriptTiming: toJSON() メソッド"
short-title: toJSON()
slug: Web/API/PerformanceScriptTiming/toJSON
l10n:
  sourceCommit: 2f3bc982aa82fe341afb61f09f8fa1599d319c6c
---

{{APIRef("Performance API")}}{{SeeCompatTable}}

**`toJSON()`** は {{domxref("PerformanceScriptTiming")}} インターフェイスのメソッドで、`PerformanceScriptTiming` オブジェクトを表す JSON シリアライズ可能なプレーンオブジェクトを返します。

[JSON](/ja/docs/Glossary/JSON) のシリアライズ中に `PerformanceScriptTiming` オブジェクトが検出されると、このメソッドは {{jsxref("JSON.stringify()")}} によって自動的に呼び出されます。

## 構文

```js-nolint
toJSON()
```

### 引数

なし。

### 返値

次のプロパティを含む JSON シリアライズ可能なプレーンオブジェクトです。

- {{domxref("PerformanceEntry/name", "name")}}
- {{domxref("PerformanceEntry/entryType", "entryType")}}
- {{domxref("PerformanceEntry/startTime", "startTime")}}
- {{domxref("PerformanceEntry/duration", "duration")}}
- {{domxref("PerformanceEntry/navigationId", "navigationId")}}
- {{domxref("PerformanceScriptTiming/invoker", "invoker")}}
- {{domxref("PerformanceScriptTiming/invokerType", "invokerType")}}
- {{domxref("PerformanceScriptTiming/windowAttribution", "windowAttribution")}}
- {{domxref("PerformanceScriptTiming/executionStart", "executionStart")}}
- {{domxref("PerformanceScriptTiming/forcedStyleAndLayoutDuration", "forcedStyleAndLayoutDuration")}}
- {{domxref("PerformanceScriptTiming/pauseDuration", "pauseDuration")}}
- {{domxref("PerformanceScriptTiming/sourceURL", "sourceURL")}}
- {{domxref("PerformanceScriptTiming/sourceFunctionName", "sourceFunctionName")}}
- {{domxref("PerformanceScriptTiming/sourceCharPosition", "sourceCharPosition")}}

それぞれのプロパティの値は、そのままコピーされます。

{{domxref("Window")}} は `toJSON()` 操作を提供していないため、返されたオブジェクトには {{domxref("PerformanceScriptTiming/window", "window")}} プロパティは含まれません。

## 例

### toJSON() を直接呼び出す

この例では、`PerformanceScriptTiming` オブジェクトを取得します。`toJSON()` を直接呼び出すと、プレーンオブジェクトが返ります。そのプロパティは元のオブジェクトの対応するプロパティと同じ値を持ちます。

```js
const observer = new PerformanceObserver((list) => {
  list.getEntries().forEach((entry) => {
    const scriptTiming = entry.scripts[0];

    const json = scriptTiming.toJSON();
    console.log(json); // プレーンオブジェクト
    console.log(typeof json); // "object"
    console.log(json.sourceURL); // scriptTiming.sourceURL と同じ値
  });
});

observer.observe({ type: "long-animation-frame", buffered: true });
```

### JSON 文字列へのシリアライズ

前の例のコールバック内で、`toJSON()` メソッドを自動的に呼び出す {{jsxref("JSON.stringify()")}} を使用して、同じオブジェクトをシリアライズできます。

```js
console.log(JSON.stringify(scriptTiming));
```

次のような JSON 文字列が記録されます（読みやすく整形されています）。

```json
{
  "name": "script",
  "entryType": "script",
  "startTime": 11803.25,
  "duration": 49.25,
  "navigationId": 2463,
  "invoker": "DOMWindow.onclick",
  "invokerType": "event-listener",
  "windowAttribution": "self",
  "executionStart": 11803.25,
  "forcedStyleAndLayoutDuration": 0.5,
  "pauseDuration": 0.25,
  "sourceURL": "https://web.dev/js/index-ffde4443.js",
  "sourceFunctionName": "myClickHandler",
  "sourceCharPosition": 17796
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{jsxref("JSON")}}
