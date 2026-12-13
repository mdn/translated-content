---
title: "Notification: requireInteraction プロパティ"
short-title: requireInteraction
slug: Web/API/Notification/requireInteraction
l10n:
  sourceCommit: aa8fa82a902746b0bd97839180fc2b5397088140
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`requireInteraction`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、ユーザーがクリックするか閉じるかするまで、通知が自動的に閉じずに残るべきであることを示す論理値を返します。

> [!NOTE]
> このプロパティの値は、{{domxref("Notification.Notification", "Notification()")}} コンストラクターのオプションオブジェクトで `requireInteraction` を `true` に設定して通知を作成するときに設定できます。

## 値

論理値です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)
