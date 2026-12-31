---
title: "PerformanceEntry: navigationId プロパティ"
short-title: navigationId
slug: Web/API/PerformanceEntry/navigationId
l10n:
  sourceCommit: 5b9e4bb67e5cb4bb2b780e7338a6560463e5a1a7
---

{{APIRef("Performance API")}}{{SeeCompatTable}}

**`navigationId`** は {{domxref("PerformanceEntry")}} インターフェイスの読み取り専用プロパティで、このペイントが発生したナビゲーションの ID を返します。

## 値

対応する {{domxref("PerformanceNavigationTiming")}} または {{domxref("PerformanceSoftNavigation")}} 項目と照合できる整数です。

## 解説

{{domxref("PerformanceSoftNavigation")}} 項目を使用すると、ソフトナビゲーションを行うコードに介入することなく、{{glossary("Soft Navigation", "ソフトナビゲーション")}} が発生したタイミングを測定できます。

これにより、[パフォーマンス API](/ja/docs/Web/API/Performance_API) が使用するパフォーマンスタイムラインを分割し、パフォーマンス測定値を発生元のナビゲーションに対応付けることができます。パフォーマンス項目は事後に生成され、遅延する可能性があるため、以前のナビゲーションに関連する場合があります。現在の URL に関連すると仮定することはできません。`navigationId` は、その項目がどのナビゲーションで発生したかを示します。

### `navigationId` とソフトナビゲーションの Largest Contentful Paint の測定

{{glossary("Soft Navigation", "ソフトナビゲーション")}}では、URL が更新される前に発生するペイントは、ナビゲーション元の場所を参照する `navigationId` を持ちます。進行中のソフトナビゲーションの {{Glossary("Largest Contentful Paint", "Largest Contentful Paint (LCP)")}} を測定する場合、ナビゲーション先の場所に関連付けたいことが多いでしょう。LCP の場合、メトリクスを計算する際に `navigationId` にかかわらず関連するすべてのペイントを考慮するには、{{domxref("PerformanceSoftNavigation.getLargestInteractionContentfulPaint()")}} と {{domxref("InteractionContentfulPaint.interactionId")}} がより効果的です。

## 例

### ソフトナビゲーションの `navigationId` を記録する

この例では、ブラウザーのパフォーマンスタイムラインに記録される新しい `soft-navigation` パフォーマンス項目を記録するために {{domxref("PerformanceObserver")}} を使用します。`buffered` オプションを使用して、オブザーバーの作成前の項目にアクセスします。

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log("Soft Nav:", entry.startTime, entry.navigationId);
  }
});
observer.observe({ type: "soft-navigation", buffered: true });
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
