---
title: "Notification: image プロパティ"
short-title: image
slug: Web/API/Notification/image
l10n:
  sourceCommit: 922949d1d9793e97e4cf9f2513a967e74b0171cf
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}}{{SeeCompatTable}} {{AvailableInWorkers}}

**`image`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、通知の本文の一部として表示される大きな画像（ニュース写真や商品のサムネイルなど）の URL を含む文字列を返します。3 つの画像オプション（`image`、`icon`、`badge`）の中で、最も視覚的な優先度が高くなります。

3 種類の画像オプションの比較については、[画像の異なる通知](/ja/docs/Web/API/ServiceWorkerRegistration/showNotification#画像の異なる通知)を参照してください。

## 値

文字列です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
