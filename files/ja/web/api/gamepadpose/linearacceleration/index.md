---
title: "GamepadPose: linearAcceleration プロパティ"
short-title: linearAcceleration
slug: Web/API/GamepadPose/linearAcceleration
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("WebVR API")}}{{non-standard_header}}

**`linearAcceleration`** は {{domxref("GamepadPose")}} インターフェイスの読み取り専用プロパティで、{{domxref("Gamepad")}} の線加速度ベクトル（メートル毎秒毎秒）を表す配列を返します。

言い換えると、センサーの `x` 軸・`y` 軸・`z` 軸方向の現在の加速度です。

## 値

{{jsxref("Float32Array")}}、もしくはゲームパッドが線加速度データを提供できないときは `null` です。

## 例

TBD

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [WebVR API](/ja/docs/Web/API/WebVR_API)
- [ゲームパッド API](/ja/docs/Web/API/Gamepad_API)
