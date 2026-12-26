---
title: WebXR DOM オーバーレイ
slug: Web/CSS/Guides/WebXR_DOM_overlays
l10n:
  sourceCommit: 52a247932646cc4cb4b3a9bb50d7bd66d1fdc713
---

没入型ウェブ仕様である **WebXR DOM オーバーレイ**モジュールは、没入型仮想現実 (VR) または拡張現実 (AR) セッション中に、テキストやコントロールなどの HTML コンテンツを表示できるようにするため、[WebXR 機器 API](/ja/docs/Web/API/WebXR_Device_API) を拡張します。

一般的な WebXR セッションでは、コンテンツは、AR では現実世界のカメラ映像の上に重ね合わせられた WebGL キャンバスに、VR では没入型の全画面表示としてレンダリングされ、端末はユーザーの位置と向きを追跡します。
DOM オーバーレイは、単一の DOM 要素とその子孫要素を、この表示の上にある背景が透明な二次元矩形としてレンダリングします。これにより、メニューやダイアログなどの対話的でスタイル設定可能な要素を没入型体験内に表示できます。

ウェブページが没入型 AR または VR 環境で表示されている場合、{{cssxref(":xr-overlay")}} 擬似クラスは DOM オーバーレイ要素に一致し、背後のコンテンツに合わせて適切にスタイル設定できるようにします。

## リファレンス

### 擬似クラス

- {{cssxref(":xr-overlay")}}

### イベント

- {{domxref("Element")}} イベント
  - {{domxref("Element/beforexrselect_event", "beforexrselect")}}

### インターフェイス

- {{domxref("XRSession")}}
  - {{domxref("XRSession.domOverlayState", "domOverlayState")}} プロパティ

## ガイド

- [WebXR の基礎](/ja/docs/Web/API/WebXR_Device_API/Fundamentals)
  - : WebXR 機器 API の基礎を紹介します。

## 関連概念

- [CSS 擬似クラス](/ja/docs/Web/CSS/Reference/Selectors/Pseudo-classes)
  - {{CSSxRef(":modal")}}
  - {{CSSxRef(":fullscreen")}}
  - {{CSSxRef(":picture-in-picture")}}

- [WebXR 機器 API](/ja/docs/Web/API/WebXR_Device_API)
  - {{domxref("XRWebGLLayer")}} インターフェイス

## 仕様書

{{Specifications}}

## 関連情報

- [重ね合わせコンテキスト](/ja/docs/Web/CSS/Guides/Positioned_layout/Stacking_context)
- [CSSOM View モジュール](/ja/docs/Web/CSS/Guides/CSSOM_view)
- [CSSOM View API](/ja/docs/Web/API/CSSOM_view_API)
