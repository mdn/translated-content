---
title: "GamepadHapticActuator: pulse() メソッド"
short-title: pulse()
slug: Web/API/GamepadHapticActuator/pulse
l10n:
  sourceCommit: 2eb93d648e77aba083dff71b6a2e3fa115fc41e3
---

{{APIRef("Gamepad API")}}{{non-standard_header}}

**`pulse()`** は {{domxref("GamepadHapticActuator")}} インターフェイスのメソッドで、指定された期間、特定の強度でハードウェアパルスを作成します。

## 構文

```js-nolint
pulse(value, duration)
```

### 引数

- `value`
  - : パルスの強度を表す double 。これはハードウェアの型によって異なりますが、通常は 0.0 (強度なし) から 1.0 (完全な強度) の値を取ります。
- `duration`
  - : パルスの持続時間をミリ秒で表す double 。

> [!NOTE]
> `pulse()` を繰り返し呼び出すと、まだ処理中の以前の呼び出しを上書きします。

### 返り値

パルスが正常に完了したときに `true` の値で解決される promise 。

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
