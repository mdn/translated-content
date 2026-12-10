---
title: TrustedScript
slug: Web/API/TrustedScript
l10n:
  sourceCommit: 6bb81a788ff71f726e32d16757c99d5c45a7edf9
---

{{APIRef("Trusted Types API")}}{{AvailableInWorkers}}

**`TrustedScript`** は{{domxref("Trusted Types API", "信頼型 API", "", "nocode")}} のインターフェイスで、スクリプトを実行する可能性のある[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)に開発者が挿入できる、コンパイルされていないスクリプト本体を持つ文字列を表します。これらのオブジェクトは {{domxref("TrustedTypePolicy.createScript","TrustedTypePolicy.createScript()")}} によって作成されるため、コンストラクターはありません。

**TrustedScript** オブジェクトの値は、オブジェクトの作成時に設定され、公開されたセッターが存在しないため、JavaScript によって変更することはできません。

## インスタンスメソッド

- {{domxref("TrustedScript.toJSON()")}}
  - : `TrustedScript` オブジェクトを表す文字列を返します。{{domxref("TrustedScript.toString()")}} と同じ値です。{{jsxref("JSON.stringify()")}} によって自動的に呼び出されます。
- {{domxref("TrustedScript.toString()")}}
  - : 文字列で、無害化されたスクリプトです。

## 例

定数 `sanitized` は、信頼型ポリシーによって作成されたオブジェクトです。

```js
const sanitized = scriptPolicy.createScript("eval('2 + 2')");
console.log(sanitized); /* TrustedScript オブジェクト */
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Prevent DOM-based cross-site scripting vulnerabilities with Trusted Types](https://web.dev/articles/trusted-types)
