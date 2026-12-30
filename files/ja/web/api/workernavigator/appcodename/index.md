---
title: "WorkerNavigator: appCodeName プロパティ"
short-title: appCodeName
slug: Web/API/WorkerNavigator/appCodeName
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}{{AvailableInWorkers("worker")}}

**`appCodeName`** は {{domxref("WorkerNavigator")}} インターフェイスの読み取り専用プロパティで、どのブラウザーでも常に `"Mozilla"` となります。このプロパティは互換性のためにのみ残されています。

> [!NOTE]
> このプロパティが実際の製品名を返すことを期待しないでください。すべてのブラウザーが、このプロパティの値として `"Mozilla"` を返します。

## 値

文字列 `"Mozilla"` です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("WorkerNavigator.appName")}}
- {{domxref("WorkerNavigator.product")}}
