---
title: "WorkerNavigator: product プロパティ"
short-title: product
slug: Web/API/WorkerNavigator/product
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}{{AvailableInWorkers("worker")}}

**`product`** は {{domxref("WorkerNavigator")}} インターフェイスの読み取り専用プロパティで、どのブラウザーでも常に `"Gecko"` です。このプロパティは互換性のためにのみ残されています。

> [!NOTE]
> このプロパティが実際の製品名を返すことを頼りにしないでください。すべてのブラウザーが、このプロパティの値として `"Gecko"` を返します。

## 値

`"Gecko"` という文字列です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("WorkerNavigator.appCodeName")}}
- {{domxref("WorkerNavigator.appName")}}
