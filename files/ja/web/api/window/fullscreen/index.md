---
title: "Window: fullScreen プロパティ"
short-title: fullScreen
slug: Web/API/Window/fullScreen
l10n:
  sourceCommit: b9569fcd65bb09ea7e032ef0938185eccdc2d9c4
---

{{APIRef}}{{Non-standard_Header}}

**`fullScreen`** は `Window` インターフェイスのプロパティで、そのウィンドウが全画面モードで表示されているかどうかを示します。

通常のウィンドウと全画面との間で切り替えが行われると、対応するウィンドウで "resize" イベントが発生します。

## 値

論理値で、`true` はこのウィンドウが全画面モードであることを示し、`false` はそうでないことを示します。

## 例

```js
if (window.fullScreen) {
  // 全画面モードです
} else {
  // 全画面モードではありません
}
```

## ブラウザーの互換性

{{Compat}}
