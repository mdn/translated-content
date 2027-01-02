---
title: "MediaList: deleteMedium() メソッド"
short-title: deleteMedium()
slug: Web/API/MediaList/deleteMedium
l10n:
  sourceCommit: 1759afe30edd337bbf8954e368c9c9889f6e865e
---

{{APIRef("CSSOM")}}

`deleteMedium()` は {{DOMxRef("MediaList")}} インターフェイスのメソッドで、この `MediaList` から指定されたメディアクエリーを削除します。

## Syntax

```js-nolint
deleteMedium(medium)
```

### 引数

- `medium`
  - : リストから削除するメディアクエリーを含む文字列です。

### 返値

なし ([undefined](/ja/docs/Web/JavaScript/Reference/Global_Objects/undefined))。

### 例外

- `NotFoundError` {{domxref("DOMException")}}
  - : 削除するメディアクエリーがリスト内にない場合に発生します。

## 例

以下のコードは、現在の文書に適用される最初のスタイルシートに関連付けられている `MediaList` からメディアクエリー `print` を削除します。

```js
const stylesheet = document.styleSheets[0];
stylesheet.media.deleteMedium("print");
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
