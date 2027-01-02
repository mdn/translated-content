---
title: "HTMLFontElement: face プロパティ"
short-title: face
slug: Web/API/HTMLFontElement/face
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

古い **`HTMLFontElement.face`** プロパティは、HTML の [`face`](/ja/docs/Web/HTML/Reference/Elements/font#face) 属性を反映した文字列で、1 つ以上のフォント名のカンマ区切りリストが入ります。

文書テキストは既定スタイルで、クライアントのブラウザーが対応している先頭のフォントフェイスで描画されます。
指定されたフォントがローカルシステムにインストールされていない場合、ブラウザーは通常、そのシステムのプロポーショナルまたは固定幅フォントがデフォルトになります。

文字列の形式は以下の HTML マイクロ構文のいずれかに従う必要があります。

| マイクロ構文                               | 説明                                                       | 例                |
| ------------------------------------------ | ---------------------------------------------------------- | ----------------- |
| 1 つ以上の有効なフォントファミリー名の一覧 | _ローカルシステムに存在する必要があるフォント名のリスト。_ | `courier,verdana` |

## 値

文字列です。

## 例

```js
// HTML 内に <font id="f"> 要素があると仮定

const f = document.getElementById("f");
f.face = "arial";
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 所属先の {{domxref("HTMLFontElement")}} インターフェイス
