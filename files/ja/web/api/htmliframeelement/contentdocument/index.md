---
title: "HTMLIFrameElement: contentDocument プロパティ"
short-title: contentDocument
slug: Web/API/HTMLIFrameElement/contentDocument
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}

**`contentDocument`** は {{domxref("HTMLIFrameElement")}} インターフェイスの読み取り専用プロパティで、iframe とその iframe の親文書が[同一オリジン](/ja/docs/Web/Security/Defenses/Same-origin_policy)であった場合、[`Document`](/ja/docs/Web/API/Document)（すなわち、インラインフレーム内の閲覧コンテキスト内にあるアクティブな文書）を返します。そうでなければ `null` を返します。

## contentDocument の例

```js
const iframeDocument = document.querySelector("iframe").contentDocument;

iframeDocument.body.style.backgroundColor = "blue";
// これにより iframe が青くなる
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
