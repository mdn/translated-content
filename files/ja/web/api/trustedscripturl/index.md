---
title: TrustedScriptURL
slug: Web/API/TrustedScriptURL
l10n:
  sourceCommit: 6bb81a788ff71f726e32d16757c99d5c45a7edf9
---

{{APIRef("Trusted Types API")}}{{AvailableInWorkers}}

**`TrustedScriptURL`** は{{domxref("Trusted Types API", "信頼型 API", "", "nocode")}} のインターフェイスで、外部スクリプトの URL として解釈する[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)に開発者が挿入できる文字列を表します。これらのオブジェクトは {{domxref("TrustedTypePolicy.createScriptURL","TrustedTypePolicy.createScriptURL()")}} によって作成されるため、コンストラクターはありません。

`TrustedScriptURL` オブジェクトの値は、オブジェクトの作成時に設定され、公開されたセッターが存在しないため、JavaScript によって変更することはできません。

## インスタンスメソッド

- {{domxref("TrustedScriptURL.toJSON()")}}
  - : `TrustedScriptURL` オブジェクトを表す文字列を返します。{{domxref("TrustedScriptURL.toString()")}} と同じ値です。{{jsxref("JSON.stringify()")}} によって自動的に呼び出されます。
- {{domxref("TrustedScriptURL.toString()")}}
  - : 文字列で、無害化された URL です。

## 例

定数 `sanitized` は、信頼型ポリシーによって作成されたオブジェクトです。

```js
const sanitized = scriptPolicy.createScriptURL(
  "https://example.com/my-script.js",
);
console.log(sanitized); /* TrustedScriptURL オブジェクト */
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Prevent DOM-based cross-site scripting vulnerabilities with Trusted Types](https://web.dev/articles/trusted-types)
