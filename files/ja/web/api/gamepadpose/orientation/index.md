---
title: "GamepadPose: orientation プロパティ"
short-title: orientation
slug: Web/API/GamepadPose/orientation
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("WebVR API")}}{{non-standard_header}}

**`orientation`** は {{domxref("GamepadPose")}} の読み取り専用プロパティで、{{domxref("Gamepad")}} の向きをクォータニオン値で返します。

値は、以下の値からなる {{jsxref("Float32Array")}} です。

- ピッチ: X 軸のまわりの回転です。
- ヨー: Y 軸のまわりの回転です。
- ロール: Z 軸のまわりの回転です。
- w: 4 次元目 (通常は 1) です。

向きのうちヨー（y 軸のまわりの回転）は、センサーから値を最初に取得したときのヨーの初期値からの相対値です。

## 値

{{jsxref("Float32Array")}}、もしくは VR センサーが向きデータを提供できない場合は `null` です。

## 例

TBD

> [!NOTE]
> 向き `{ x: 0, y: 0, z: 0, w: 1 }` が「前」とみなされます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [WebVR API](/ja/docs/Web/API/WebVR_API)
- [Gamepad API](/ja/docs/Web/API/Gamepad_API)
