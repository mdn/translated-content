---
title: "Document: URL プロパティ"
short-title: URL
slug: Web/API/Document/URL
l10n:
  sourceCommit: b9569fcd65bb09ea7e032ef0938185eccdc2d9c4
---

{{APIRef("DOM")}}

**`URL`** は {{domxref("Document")}} インターフェイスの読み取り専用プロパティで、文書の位置を文字列で返します。

## 値

この文書の URL が入った文字列です。

## 例

### HTML

```html
<p id="urlText">
  URL:<br />
  <span id="url">URL がここに表示されます</span>
</p>
```

### JavaScript

```js
document.getElementById("url").textContent = document.URL;
```

### 結果

{{EmbedLiveSample("Examples", "100%", 100)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 同じ値を返す {{domxref("document.documentURI")}} プロパティ
