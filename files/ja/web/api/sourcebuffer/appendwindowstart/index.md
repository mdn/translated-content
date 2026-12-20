---
title: "SourceBuffer: appendWindowStart プロパティ"
short-title: appendWindowStart
slug: Web/API/SourceBuffer/appendWindowStart
l10n:
  sourceCommit: 702cd9e4d2834e13aea345943efc8d0c03d92ec9
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

**`appendWindowStart`** は {{domxref("SourceBuffer")}} インターフェイスのプロパティで、追加ウィンドウ（[append window](https://w3c.github.io/media-source/#append-window)）の始まりのタイムスタンプを制御します。 タイムスタンプの範囲は、`SourceBuffer` に追加されるメディアデータをフィルターするために使用できます。 この範囲内のタイムスタンプを持つコード化されたメディアフレームは追加されますが、範囲外のものは除外されます。

`appendWindowStart` のデフォルト値はプレゼンテーションの開始時点であり、これは再生可能なメディアの開始時間です。

## 値

double 型で、追加ウィンドウの開始時間を秒単位で示します。

### 例外

このプロパティに新しい値を設定すると、次の例外が発生する場合があります。

- `InvalidAccessError` {{domxref("DOMException")}}
  - : 値を 0 未満、または {{domxref("SourceBuffer.appendWindowEnd")}} 以上の値に設定しようとした場合に発生します。
- `InvalidStateError` {{domxref("DOMException")}}
  - : この {{domxref("SourceBuffer")}} オブジェクトが更新中（つまり、その {{domxref("SourceBuffer.updating")}} プロパティが現在 `true`）であるか、この `SourceBuffer` が {{domxref("MediaSource")}} から取り除かれている場合に発生します。

## 例

TBD

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("MediaSource")}}
- {{domxref("SourceBufferList")}}
