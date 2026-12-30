---
title: "SourceBuffer: mode プロパティ"
short-title: mode
slug: Web/API/SourceBuffer/mode
l10n:
  sourceCommit: 702cd9e4d2834e13aea345943efc8d0c03d92ec9
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

**`mode`** は {{domxref("SourceBuffer")}} インターフェイスのプロパティで、メディアセグメントを `SourceBuffer` に任意の順序で追加できるか、厳密な順序で追加できるかを制御します。

使用可能な 2 つの値は次のとおりです。

- `segments`: メディアセグメントのタイムスタンプが、セグメントの再生順序を決定します。
  セグメントは、任意の順序で `SourceBuffer` に追加できます。
- `sequence`: セグメントが `SourceBuffer` に追加される順序により、セグメントの再生順序を決定します。
  セグメントのタイムスタンプは、この順序に従ってセグメントに対して自動的に生成されます。

`mode` 値は、`MediaSource.addSourceBuffer()` を使用して `SourceBuffer` が作成されるときに最初に設定されます。
メディアセグメントにタイムスタンプが既に存在する場合、値は `segments` に設定されます。 そうでない場合、値は `sequence` に設定されます。

初期値が `sequence` のときに `mode` プロパティ値を `segments` に設定しようとすると、例外が発生します。
`sequence` モードでは、既存のセグメントの順序を維持する必要があります。
ただし、値を `segments` から `sequence` に変更することはできます。
これは、再生順序が固定され、これを反映するために新しいタイムスタンプが生成されることを意味します。

このプロパティは、`SourceBuffer` が {{domxref("SourceBuffer.appendBuffer","appendBuffer()")}} または {{domxref("SourceBuffer.remove","remove()")}} の呼び出しを処理している間は変更できません。

## 値

文字列です。

### 例外

このプロパティに新しい値を設定すると、次の例外が発生する場合があります。

- `InvalidAccessError` {{domxref("DOMException")}}
  - : 初期値が `sequence` の場合に、値を `segments` に設定しようとした場合に発生します。
- `InvalidStateError` {{domxref("DOMException")}}
  - : {{domxref("SourceBuffer")}} オブジェクトが更新中（つまり、その {{domxref("SourceBuffer.updating")}} プロパティが現在 `true`）、この `SourceBuffer` に追加された最後のメディアセグメントが不完全、またはこの `SourceBuffer` が {{domxref("MediaSource")}} から取り除かれていた場合に発生します。

## 例

このスニペットは、現在 `sourceBuffer` のモードが `'segments'` に設定されている場合、それを `'sequence'` に設定します。 したがって、再生順序はメディアセグメントを追加した順に設定されます。

```js
const curMode = sourceBuffer.mode;
if (curMode === "segments") {
  sourceBuffer.mode = "sequence";
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("MediaSource")}}
- {{domxref("SourceBufferList")}}
