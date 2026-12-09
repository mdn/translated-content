---
title: "Notification: badge プロパティ"
short-title: badge
slug: Web/API/Notification/badge
l10n:
  sourceCommit: 922949d1d9793e97e4cf9f2513a967e74b0171cf
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`badge`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、ウェブアプリケーション自体を表す小さなアイコンの URL を含む文字列を返します。通知全体を表示する空間が足りない場合（例えばステータスバー）に、プラットフォームがこのバッジを使用します。Android では、バッジは最大 4 倍のディスプレイ解像度（約 96 × 96px）に対応する必要があります。また、画像は自動的にマスクされ、単色のシルエットになります。

3 種類の画像オプションの比較については、[異なる画像を使った通知](/ja/docs/Web/API/ServiceWorkerRegistration/showNotification#notifications_with_different_images)を参照してください。

## 値

URL が入った文字列です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
