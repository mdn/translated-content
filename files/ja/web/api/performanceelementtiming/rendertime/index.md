---
title: "PerformanceElementTiming: renderTime プロパティ"
short-title: renderTime
slug: Web/API/PerformanceElementTiming/renderTime
l10n:
  sourceCommit: b9569fcd65bb09ea7e032ef0938185eccdc2d9c4
---

{{APIRef("Performance API")}}{{SeeCompatTable}}

**`renderTime`** は {{domxref("PerformanceElementTiming")}} インターフェイスの読み取り専用プロパティで、関連付けられた要素の描画時刻を返します。

## 値

その要素の描画時間を表す {{domxref("DOMHighResTimeStamp")}} です。

画像の場合、これは**画像の描画タイムスタンプ**になります。これは画像が完全に読み込まれた後に発生する次のペイントとして定義されます。[Timing-Allow-Origin](/ja/docs/Web/HTTP/Reference/Headers/Timing-Allow-Origin) ヘッダーによって定義されています。タイミング許可チェックが失敗した場合、これは `0` を返します。

テキストノードの場合、これは **テキスト描画タイムスタンプ** になります。これは、要素にテキストが描画されるようになったタイミングを定義します。

### 別オリジンの画像のレンダリング時間

セキュリティ上の理由から、リソースがオリジン間リクエストである場合、以前は `renderTime` プロパティの値が `0` になりました。この場合の代替ととして `loadTime` プロパティを使用する必要がありました。

ブラウザーは、このような状況では[わずかに粗くしたレンダリング時間を公開するようになった可能性があります](https://github.com/w3c/paint-timing/issues/104)<sup>(英語)</sup>。[ブラウザーの互換性](#ブラウザーの互換性)を確認してください。

より正確な別オリジンの画像のレンダリング時間情報を公開するには、{{HTTPHeader("Timing-Allow-Origin")}} HTTP レスポンスヘッダーを設定する必要があります。

例えば、`https://developer.mozilla.org` で正確な `renderTime` を表示できるようにするには、別オリジンのリソースで次のヘッダーを送信します。

```http
Timing-Allow-Origin: https://developer.mozilla.org
```

別の方法として、項目の `renderTime` が `0` でなければその値を返し、それ以外の場合はこの項目の {{domxref("PerformanceElementTiming.loadTime", "loadTime")}} の値を返す {{domxref("PerformanceEntry.startTime", "startTime")}} を使用することもできます。ただし、メトリクスをより正確にするために、{{HTTPHeader("Timing-Allow-Origin")}} ヘッダーを設定することを推奨します。

`startTime` を使用する場合、`renderTime` が使用されたかどうかを確認することで、不正確さにフラグを立てることができます。

```js
const isRenderTime = Boolean(entry.renderTime);
```

## 例

### `renderTime` のログ出力

この例では、[`elementtiming`](/ja/docs/Web/HTML/Reference/Attributes/elementtiming) 属性を追加して {{HTMLElement("img")}} 要素を監視しています。 {{domxref("PerformanceObserver")}} は `"element"` 型のパフォーマンス項目をすべて取得するために登録され、オブザーバー作成前のデータにアクセスするために `buffered` フラグを用います。 `entry.renderTime` を呼び出すと、画像要素のレンダリング時刻を返します。

```html
<img
  src="image.jpg"
  alt="a nice image"
  elementtiming="big-image"
  id="myImage" />
```

```js
const observer = new PerformanceObserver((list) => {
  list.getEntries().forEach((entry) => {
    if (entry.identifier === "big-image") {
      console.log(entry.renderTime);
    }
  });
});
observer.observe({ type: "element", buffered: true });
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
