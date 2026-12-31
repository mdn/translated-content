---
title: "PerformanceLongAnimationFrameTiming: toJSON() メソッド"
short-title: toJSON()
slug: Web/API/PerformanceLongAnimationFrameTiming/toJSON
l10n:
  sourceCommit: 2f3bc982aa82fe341afb61f09f8fa1599d319c6c
---

{{APIRef("Performance API")}}{{SeeCompatTable}}

**`toJSON()`** は {{domxref("PerformanceLongAnimationFrameTiming")}} インターフェイスのメソッドで、`PerformanceLongAnimationFrameTiming` オブジェクトを表す JSON シリアライズ可能なプレーンオブジェクトを返します。

[JSON](/ja/docs/Glossary/JSON) のシリアライズ中に `PerformanceLongAnimationFrameTiming` オブジェクトが検出されると、このメソッドは {{jsxref("JSON.stringify()")}} によって自動的に呼び出されます。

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
- {{domxref("PerformanceLongAnimationFrameTiming/paintTime", "paintTime")}}
- {{domxref("PerformanceLongAnimationFrameTiming/presentationTime", "presentationTime")}}
- {{domxref("PerformanceLongAnimationFrameTiming/renderStart", "renderStart")}}
- {{domxref("PerformanceLongAnimationFrameTiming/styleAndLayoutStart", "styleAndLayoutStart")}}
- {{domxref("PerformanceLongAnimationFrameTiming/firstUIEventTimestamp", "firstUIEventTimestamp")}}
- {{domxref("PerformanceLongAnimationFrameTiming/blockingDuration", "blockingDuration")}}
- {{domxref("PerformanceLongAnimationFrameTiming/scripts", "scripts")}}

それぞれのプロパティの値は、そのままコピーされます。返されたオブジェクトが {{jsxref("JSON.stringify()")}} に渡されると、`scripts` 配列内のオブジェクトは {{domxref("PerformanceScriptTiming/toJSON", "PerformanceScriptTiming.toJSON()")}} を使用してさらにシリアライズされます。

## 例

### toJSON() を直接呼び出す

この例では、`PerformanceLongAnimationFrameTiming` オブジェクトを取得します。`toJSON()` を直接呼び出すと、プレーンオブジェクトが返ります。そのプロパティは元のオブジェクトの対応するプロパティと同じ値を持ちます。

```js
const observer = new PerformanceObserver((list) => {
  list.getEntries().forEach((entry) => {
    const json = entry.toJSON();
    console.log(json); // プレーンオブジェクト
    console.log(typeof json); // "object"
    console.log(json.blockingDuration); // entry.blockingDuration と同じ値
  });
});

observer.observe({ type: "long-animation-frame", buffered: true });
```

### JSON 文字列へのシリアライズ

前の例のコールバック内で、`toJSON()` メソッドを自動的に呼び出す {{jsxref("JSON.stringify()")}} を使用して、同じオブジェクトをシリアライズできます。

```js
console.log(JSON.stringify(entry));
```

次のような JSON 文字列が記録されます（読みやすく整形されています）。

```json
{
  "name": "long-animation-frame",
  "entryType": "long-animation-frame",
  "startTime": 11802.25,
  "duration": 60.5,
  "navigationId": 2463,
  "paintTime": 11862.75,
  "presentationTime": 11868.5,
  "renderStart": 11859.5,
  "styleAndLayoutStart": 11859.5,
  "firstUIEventTimestamp": 11801.25,
  "blockingDuration": 2.5,
  "scripts": [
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
  ]
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{jsxref("JSON")}}
