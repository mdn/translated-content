---
title: "Gamepad: hapticActuators プロパティ"
short-title: hapticActuators
slug: Web/API/Gamepad/hapticActuators
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("Gamepad")}}{{non-standard_header}}

**`hapticActuators`** は {{domxref("Gamepad")}} インターフェイスの読み取り専用プロパティで、 {{domxref("GamepadHapticActuator")}} オブジェクトを含む配列を返します。各オブジェクトは、コントローラーで利用可能な触覚フィードバックハードウェアを表します。

## 値

{{domxref("GamepadHapticActuator")}} オブジェクトを含む配列。

## 例

```js
const gamepad = navigator.getGamepads()[0];

gamepad.hapticActuators[0].pulse(1.0, 200);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ゲームパッド API](/ja/docs/Web/API/Gamepad_API)
