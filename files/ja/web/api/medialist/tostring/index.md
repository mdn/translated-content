---
title: "MediaList: toString() メソッド"
short-title: toString()
slug: Web/API/MediaList/toString
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

{{APIRef("CSSOM")}}

`toString()` は {{domxref("MediaList")}} インターフェイスの{{Glossary("stringifier", "文字列化")}}メソッドで、オブジェクトの値を表す文字列を返します。値は、{{domxref("MediaList.mediaText")}} プロパティと同じ形式のメディア値をカンマで区切ったリストです。

## 構文

```js-nolint
toString()
```

### 引数

なし。

### 返値

文字列です。

## 例

```js
const firstStyleSheet = document.styleSheets[0]; // 文書の最初のスタイルシート
const mediaList = firstStyleSheet.media; // スタイルシートの mediaList

// `media` テキストをメディアクエリー値に設定
mediaList.mediaText = "SCREEN AND (140PX <= WIDTH <= 380PX)";

// 2 番目のメディア値を追加
mediaList.appendMedium("SCREEN AND (ORIENTATION: LANDSCAPE))");

// 誤って同じメディアクエリーを再度追加
mediaList.appendMedium("SCREEN AND (ORIENTATION: LANDSCAPE))");

console.log(mediaList.toString());
// "screen and (140px <= width <= 380px), screen and (orientation: landscape)"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("MediaList.mediaText")}}
- {{domxref("MediaList.appendMedium()")}}
- [メディアクエリー](/ja/docs/Web/CSS/Guides/Media_queries)
- [メディアクエリーの使用](/ja/docs/Web/CSS/Guides/Media_queries/Using)
