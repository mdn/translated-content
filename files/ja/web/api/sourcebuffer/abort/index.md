---
title: "SourceBuffer: abort() メソッド"
short-title: abort()
slug: Web/API/SourceBuffer/abort
l10n:
  sourceCommit: 759102220c07fb140b3e06971cd5981d8f0f134f
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

{{domxref("SourceBuffer")}} インターフェイスの **`abort()`** メソッドは、現在のセグメントを中止し、セグメントパーサーをリセットします。

## 構文

```js-nolint
abort()
```

### 引数

なし。

### 返値

なし ({{jsxref("undefined")}})。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : 親メディアソースの {{domxref("MediaSource.readyState")}} プロパティが `open` と等しくないか、この `SourceBuffer` が {{domxref("MediaSource")}} から取り除かれている場合に発生します。

## 例

`abort()` の仕様の説明はややわかりにくいものです。例えば、[パーサーの状態をリセットする](https://w3c.github.io/media-source/index.html#sourcebuffer-reset-parser-state)手順の第一段階を考えてみましょう。 MSE API は完全に非同期ですが、この手順は同期（ブロッキング）操作を示唆しているように見えますが、意味を成しません。

とはいえ、現在の実装では、ソースバッファーで発生している現在の追加操作（またはその他の操作）を停止し、すぐに操作を再開したい特定の状況で役立ちます。例えば、次のコードを考えてみましょう。

```js
sourceBuffer.addEventListener("updateend", (ev) => {
  // …
});

sourceBuffer.appendBuffer(buf);
```

`appendBuffer` の呼び出し後、`updateend` イベントが発生する前（つまり、バッファーは追加されているが、操作はまだ完了していない）に、ユーザーが動画を新しい時点へシークするとします。この場合、ソースバッファーで `abort()` を手動で呼び出して現在のバッファーのデコードを停止し、動画の新しい位置に関連する新しく要求されたセグメントを取得して追加します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("MediaSource")}}
- {{domxref("SourceBufferList")}}
