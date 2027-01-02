---
title: "Document: referrer プロパティ"
short-title: referrer
slug: Web/API/Document/referrer
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("DOM")}}

**`referrer`** は {{domxref("Document")}} インターフェイスの読み取り専用プロパティで、このページへリンクしていたページの [URI](https://www.w3.org/Addressing/#background) を返します。

## 値

この値は、ユーザーが（リンクではなく、例えばブックマークから）ページに直接移動した場合は空文字列になります。
プロパティはただ文字列を返すものであるため、参照先のページの DOM アクセスを提供するものではありません。

同一オリジンリクエストでは、{{HTMLElement("iframe")}} の中では、 `Document.referrer` は親ウィンドウの {{domxref("Window/location", "Window.location")}} の {{domxref("HTMLAnchorElement/href", "href")}} と同じ値で初期化されます。
オリジン間リクエストでは、既定では親の `Window.location` のオリジン ({{domxref("HTMLAnchorElement/origin", "origin")}}) になります。詳細は [Referrer-Policy: strict-origin-when-cross-origin](/ja/docs/Web/HTTP/Reference/Headers/Referrer-Policy#strict-origin-when-cross-origin) のドキュメントを参照してください。

## 例

次の例では、文書の参照元を含む文字列をログ出力します。

```js
console.log(document.referrer);
```

ユーザーが `<a href="https://www.w3.org/">W3</a>` のようなリンクからページへ移動した場合、前のドメイン（この場合は `developer.mozilla.org`）を出力します。ユーザーがページへ直接移動した場合は、空文字列を出力します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
