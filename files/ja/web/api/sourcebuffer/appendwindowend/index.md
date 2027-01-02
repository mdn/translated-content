---
title: "SourceBuffer: appendWindowEnd プロパティ"
short-title: appendWindowEnd
slug: Web/API/SourceBuffer/appendWindowEnd
l10n:
  sourceCommit: 702cd9e4d2834e13aea345943efc8d0c03d92ec9
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

**`appendWindowEnd`** は {{domxref("SourceBuffer")}} インターフェイスのプロパティで、追加ウィンドウ（[append window](https://w3c.github.io/media-source/#append-window)）の終わりのタイムスタンプを制御します。 タイムスタンプの範囲は、`SourceBuffer` に追加されるメディアデータをフィルターするために使用できます。 この範囲内のタイムスタンプを持つコード化されたメディアフレームは追加されますが、範囲外のものは除外されます。

`appendWindowEnd` のデフォルト値は正の無限大です。

## 値

double 型で、追加ウィンドウの終了時間を秒単位で示します。

### 例外

このプロパティに新しい値を設定すると、次の例外が発生する場合があります。

- `InvalidAccessError` {{domxref("DOMException")}}
  - : 値を {{domxref("SourceBuffer.appendWindowStart")}} 以下、または `NaN` に設定しようとした場合に発生します。
- `InvalidStateError` {{domxref("DOMException")}}
  - : この {{domxref("SourceBuffer")}} オブジェクトが更新中（つまり、その {{domxref("SourceBuffer.updating")}} プロパティが現在 `true`）であるか、この `SourceBuffer` が {{domxref("MediaSource")}} から取り除かれていた場合に発生します。

## 例

TBD

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("MediaSource")}}
- {{domxref("SourceBufferList")}}
