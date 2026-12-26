---
title: GamepadHapticActuator
slug: Web/API/GamepadHapticActuator
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("Gamepad API")}}

**`GamepadHapticActuator`** は[ゲームパッド API](/ja/docs/Web/API/Gamepad_API) のインターフェイスで、ユーザーに触覚フィードバックを提供するように設計されたコントローラー内のハードウェア（可能な場合）を表し、最も一般的には振動ハードウェアです。

このインターフェイスには、 {{domxref("Gamepad.hapticActuators")}} プロパティからアクセスできます。

## インスタンスプロパティ

- {{domxref("GamepadHapticActuator.effects")}} {{ReadOnlyInline}} {{experimental_inline}}
  - : アクチュエーターが対応するさまざまな触覚効果を表す列挙値の配列を返します。
- {{domxref("GamepadHapticActuator.type")}} {{deprecated_inline}} {{ReadOnlyInline}} {{non-standard_inline}}
  - : 触覚ハードウェアの種類を表す列挙値を返します。このプロパティは非推奨であり、効果の対応を検出するには `GamepadHapticActuator.effects` を使用してください。

## インスタンスメソッド

- {{domxref("GamepadHapticActuator.playEffect()")}}
  - : ハードウェアに特定の振動効果を再生させます。
- {{domxref("GamepadHapticActuator.pulse()")}} {{deprecated_inline}} {{non-standard_inline}}
  - : 指定した期間、特定の強度でハードウェアパルスを作成します。
- {{domxref("GamepadHapticActuator.reset()")}}
  - : ハードウェアの再生中の振動効果を停止します。

## 例

```js
const gamepad = navigator.getGamepads()[0];

gamepad.hapticActuators[0].pulse(1.0, 200);

gamepad.vibrationActuator.playEffect("dual-rumble", {
  startDelay: 0,
  duration: 200,
  weakMagnitude: 1.0,
  strongMagnitude: 1.0,
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ゲームパッド API](/ja/docs/Web/API/Gamepad_API)
