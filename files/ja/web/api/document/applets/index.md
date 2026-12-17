---
title: "Document: applets プロパティ"
short-title: applets
slug: Web/API/Document/applets
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("DOM")}}

**`applets`** は {{domxref("Document")}} インターフェイスの読み取り専用プロパティで、空の {{domxref("HTMLCollection")}} を返します。このプロパティは互換性のためだけに残されています。古いバージョンのブラウザーでは、文書内のアプレットのリストを返していました。

> [!NOTE]
> `<applet>` 要素の対応はすべてのブラウザーで除去されました。そのため、`document.applets` を呼び出すと常に空の集合を返します。

## 値

空の {{domxref("HTMLCollection")}} です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
