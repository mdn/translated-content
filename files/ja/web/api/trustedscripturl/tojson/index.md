---
title: "TrustedScriptURL: toJSON() メソッド"
short-title: toJSON()
slug: Web/API/TrustedScriptURL/toJSON
l10n:
  sourceCommit: 15d531b54c7f0d96ac80ef00b494fd40743d59ce
---

{{APIRef("Trusted Types API")}}{{AvailableInWorkers}}

**`toJSON()`** は {{domxref("TrustedScriptURL")}} インターフェイスのメソッドで、`TrustedScriptURL` オブジェクトを表す文字列を返します。これは {{domxref("TrustedScriptURL.toString()")}} が返す文字列と同じです。

このメソッドは、[JSON](/ja/docs/Glossary/JSON) のシリアライズ中に `TrustedScriptURL` オブジェクトに遭遇すると、{{jsxref("JSON.stringify()")}} によって自動的に呼び出されます。シリアライズされた値は、{{jsxref("JSON.parse()")}} の復元関数の中で {{domxref("TrustedTypePolicy.createScriptURL()")}} メソッドを使用して元に戻せます。このとき、ポリシーの変換が再度実行されます。

## 構文

```js-nolint
toJSON()
```

### 引数

なし。

### 返値

文字列です。

## 例

### toJSON() を直接呼び出す

この例では、`TrustedScriptURL` オブジェクトを作成します。`toJSON()` を直接呼び出すと、格納されている文字列の値が返されます。

```js
const sanitized = scriptPolicy.createScriptURL(
  "https://example.com/my-script.js",
);

const json = sanitized.toJSON();
console.log(json); // sanitized.toString() と同じ値
console.log(typeof json); // "string"
```

### JSON 文字列へのシリアライズ

前の例の `TrustedScriptURL` オブジェクトは、{{jsxref("JSON.stringify()")}} を使用してシリアライズされます。{{jsxref("JSON.stringify()")}} は `toJSON()` メソッドを自動的に呼び出します。

```js
console.log(JSON.stringify(sanitized));
```

次の JSON 文字列がログ出力されます。前後の二重引用符も、この JSON 文字列の内容に含まれます。

```json
"https://example.com/my-script.js"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
