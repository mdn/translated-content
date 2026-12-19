---
title: "WorkerNavigator: appName プロパティ"
short-title: appName
slug: Web/API/WorkerNavigator/appName
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}{{AvailableInWorkers("worker")}}

**`appName`** は {{domxref("WorkerNavigator")}} インターフェイスの読み取り専用プロパティで、どのブラウザーでも常に `"Netscape"` です。このプロパティは互換性のためにのみ残されています。

> [!NOTE]
> このプロパティが実際のブラウザー名を返すことを期待しないでください。すべてのブラウザーがこのプロパティの値として `"Netscape"` を返します。

## 値

文字列 `"Netscape"` です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("WorkerNavigator.appCodeName")}}
- {{domxref("WorkerNavigator.product")}}
