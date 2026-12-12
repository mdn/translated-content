---
title: "GamepadPose: position プロパティ"
short-title: position
slug: Web/API/GamepadPose/position
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("WebVR API")}}{{non-standard_header}}

**`position`** は {{domxref("GamepadPose")}} インターフェイスの読み取り専用プロパティで、{{domxref("Gamepad")}} の位置を三次元ベクトルで返します。

座標系は以下の通りです。

- X の正の方向はユーザーの右方向です。
- Y の正の方向は上です。
- Z の正の方向はユーザーの後ろです。

位置は原点（センサーから値が最初に取得された時の位置）からのメートル単位で計測されます。

## 値

{{jsxref("Float32Array")}}、もしくはゲームパッドが位置データを提供できないときは `null` です。

> [!NOTE]
> ユーザーエージェントは、いくつかの方法でエミュレートされた位置の値を提供する可能性があります。そうする場合でも、{{domxref("GamepadPose.hasPosition")}} は `false` を報告するべきです。

## 例

TBD

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [WebVR API](/ja/docs/Web/API/WebVR_API)
- [ゲームパッド API](/ja/docs/Web/API/Gamepad_API)
