---
title: "MediaList: appendMedium() メソッド"
short-title: appendMedium()
slug: Web/API/MediaList/appendMedium
l10n:
  sourceCommit: 84f8672adab0fdb783d02676c42a2b7ae16b3606
---

{{APIRef("CSSOM")}}

`appendMedium()` は {{DomxRef("MediaList")}} インターフェイスのメソッドで、リストにメディアクエリーを追加します。メディアクエリーがコレクション内ですでに存在する場合、このメソッドは何もしません。

## Syntax

```js-nolint
appendMedium(medium)
```

### 引数

- `medium`
  - : 追加するメディアクエリーを含む文字列です。

### 返値

なし ([undefined](/ja/docs/Web/JavaScript/Reference/Global_Objects/undefined))。

## 例

以下のコードは、現在の文書に適用される最初のスタイルシートに関連付けられている `MediaList` にメディアクエリー `print` を追加します。

```js
const stylesheet = document.styleSheets[0];
stylesheet.media.appendMedium("print");
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
