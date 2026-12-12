---
title: "URL: toJSON() メソッド"
short-title: toJSON()
slug: Web/API/URL/toJSON
l10n:
  sourceCommit: 15d531b54c7f0d96ac80ef00b494fd40743d59ce
---

{{APIRef("URL API")}} {{AvailableInWorkers}}

**`toJSON()`** は {{domxref("URL")}} インターフェイスのメソッドで、`URL` オブジェクトを表す文字列を返します。これは {{domxref("URL.toString()")}} が返す文字列と同じものです。

このメソッドは、[JSON](/ja/docs/Glossary/JSON) のシリアル化中に `URL` オブジェクトが現れると、{{jsxref("JSON.stringify()")}} によって自動的に呼び出されます。シリアル化された値は、{{jsxref("JSON.parse()")}} のリバイバー内で {{domxref("URL/URL", "URL()")}} コンストラクターを使用してデシリアライズすることができます。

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

`toJSON()` を直接呼び出すと、URL を含む文字列を返します。

```js
const url = new URL(
  "https://developer.mozilla.org/ja/docs/Web/API/URL/toString",
);

const json = url.toJSON();
console.log(json); // https://developer.mozilla.org/ja/docs/Web/API/URL/toString
console.log(typeof json); // "string"
```

### JSON 文字列にシリアライズする

前回の例の `URL` オブジェクトは、`toJSON()` メソッドを自動的に呼び出す {{jsxref("JSON.stringify()")}} を使用してシリアライズします。

```js
console.log(JSON.stringify(url));
```

この場合、文字列の内容の一部である周囲の二重引用符を含む、次の JSON 文字列が出力されます。

```json
"https://developer.mozilla.org/ja/docs/Web/API/URL/toString"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`URL.prototype.toJSON` のポリフィル (`core-js`)](https://core-js.io/docs/features/web-standards/url)
