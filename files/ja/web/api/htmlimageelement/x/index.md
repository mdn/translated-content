---
title: "HTMLImageElement: x プロパティ"
short-title: x
slug: Web/API/HTMLImageElement/x
l10n:
  sourceCommit: b9569fcd65bb09ea7e032ef0938185eccdc2d9c4
---

{{APIRef("HTML DOM")}}

**`x`** は {{domxref("HTMLImageElement")}} インターフェイスの読み取り専用プロパティで、ルート要素の原点からの相対座標で {{HTMLElement("img")}} 要素の左境界の x 座標を示します。

## 値

要素に最も近いルート要素の左端から、{{HTMLElement("img")}} 要素の境界ボックスの左端までの距離をピクセル単位で示す整数値です。最も近いルート要素とは、この画像を含む一番外側の {{HTMLElement("html")}} 要素です。画像が {{HTMLElement("iframe")}} の中にある場合、`x` はそのフレームからの相対座標です。

下の図では、左境界の端は青いパディング領域の左端です。したがって、`x` が返す値は、その点からコンテンツ領域の左端までの距離です。

![要素に関連するさまざまなボックスの関係を示す図](boxmodel-3.png)

## 例

以下の例では、`HTMLImageElement` の `x` プロパティと {{domxref("HTMLImageElement.y", "y")}} プロパティの使い方を示しています。

### HTML

```html
<img id="avatar" src="/shared-assets/images/examples/grapefruit-slice.jpg" />
<pre id="log"></pre>
```

### CSS

画像のサイズと位置を定義する CSS は次のとおりです。

```css
img {
  margin-left: 30px;
  margin-top: 20px;
  max-width: 4em;
}
```

### JavaScript

画像を取得し、その `x` と `y` の値を調べる JavaScript コードは以下のとおりです。

```js
const logBox = document.querySelector("pre");

const log = (msg) => {
  logBox.innerText += `${msg}\n`;
};

const image = document.getElementById("avatar");

log(`Image's global X: ${image.x}`);
log(`Image's global Y: ${image.y}`);
```

最後に、`HTMLImageElement` の `x` プロパティと `y` プロパティの値を調べて表示できます。

### 結果

結果の画像は次のようになります。

{{EmbedLiveSample("examples", 600, 200)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLImageElement.y")}}
