---
title: GamepadPose
slug: Web/API/GamepadPose
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("Gamepad API")}}{{non-standard_header}}

**`GamepadPose`** は[ゲームパッド API](/ja/docs/Web/API/Gamepad_API) のインターフェイスで、指定のタイムスタンプにおける [WebVR](/ja/docs/Web/API/WebVR_API) コントローラーの姿勢を表します。これには、向き・位置・速度・加速度の情報が含まれます。

このインターフェイスは、{{domxref("Gamepad.pose")}} プロパティからアクセスできます。

## インスタンスプロパティ

- {{domxref("GamepadPose.hasOrientation")}} {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : ゲームパッドが向きの情報を返すことができる (`true`) か否 (`false`) かを表す論理値を返します。
- {{domxref("GamepadPose.hasPosition")}} {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : ゲームパッドが位置の情報を返すことができる (`true`) か否 (`false`) かを表す論理値を返します。
- {{domxref("GamepadPose.position")}} {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : {{domxref("Gamepad")}} の位置を三次元ベクトルで返します。
- {{domxref("GamepadPose.linearVelocity")}} {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : {{domxref("Gamepad")}} の線速度（メートル毎秒）を返します。
- {{domxref("GamepadPose.linearAcceleration")}} {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : {{domxref("Gamepad")}} の線加速度（メートル毎秒毎秒）を返します。
- {{domxref("GamepadPose.orientation")}} {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : {{domxref("Gamepad")}} の向きをクォータニオン値で返します。
- {{domxref("GamepadPose.angularVelocity")}} {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : {{domxref("Gamepad")}} の角速度（ラジアン毎秒）を返します。
- {{domxref("GamepadPose.angularAcceleration")}} {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : {{domxref("Gamepad")}} の角加速度（メートル毎秒毎秒）を返します。

## 例

TBD.

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [WebVR API](/ja/docs/Web/API/WebVR_API)
- [ゲームパッド API](/ja/docs/Web/API/Gamepad_API)
