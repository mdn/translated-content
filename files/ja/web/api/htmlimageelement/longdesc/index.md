---
title: "HTMLImageElement: longDesc プロパティ"
short-title: longDesc
slug: Web/API/HTMLImageElement/longDesc
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`longDesc`** は {{domxref("HTMLImageElement")}} インターフェイスの非推奨プロパティで、画像の長い説明を含むテキストファイルまたは HTML ファイルの URL を指定します。これは、[`title`](/ja/docs/Web/HTML/Reference/Global_attributes/title) 属性で提供される短い説明に加えて、オプションで追加の詳細を提供するために使用できます。これは `<img>` 要素の [`longdesc`](/ja/docs/Web/HTML/Reference/Elements/img#longdesc) コンテンツ属性を反映します。

この属性は [HTML 仕様書](https://html.spec.whatwg.org/multipage/obsolete.html#element-attrdef-img-longdesc)で時代遅れとされています。将来が不確実であるため、[`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) または [`aria-details`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-details) などの WAI-ARIA の代替手段を使用する必要があります。また、{{HTMLElement("a")}} 要素を使用して画像をリンクで囲むこともできます。

## 値

空文字列（長い説明文がないことを示す）または、画像の内容の長い形式の説明文を含むファイルの URL のいずれかを指定します。

## 例

以下の古い HTML があったとします。

```html
<img
  src="taco-tuesday.jpg"
  alt="Taco Tuesday"
  longdesc="image-descriptions/taco-tuesday.html" />
```

ここでは `longDesc` を使って、画像 `taco-tuesday.jpg` の詳細な説明を HTML ファイル `image-descriptions/taco-tuesday.html` で参照できるように指定しています。

これは、次の HTML に変換する必要があります。

```html
<a href="image-descriptions/taco-tuesday.html">
  <img src="taco-tuesday.jpg" alt="Taco Tuesday" />
</a>
```

それに伴い、画像はより詳細に記述された HTML ファイルへのリンクとなります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`aria-details`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-details)
