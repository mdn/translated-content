---
title: "WorkerNavigator: platform プロパティ"
short-title: platform
slug: Web/API/WorkerNavigator/platform
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{ APIRef("HTML DOM") }}{{AvailableInWorkers("worker")}}

**`platform`** は {{domxref("WorkerNavigator")}} インターフェイスの読み取り専用プロパティで、ブラウザーのプラットフォームを表す文字列を返します。仕様では、ブラウザーは常に空文字列を返すようになっているので、このプロパティに頼らずに確実な答えを取得するようにしてください。

## 値

ブラウザーが動作しているプラットフォームを表す文字列、またはブラウザーがプラットフォームの特定を拒否した（あるいはできない）場合は空文字列を指定します。
`platform`は空文字列か、ブラウザーが実行されているプラットフォームを表す文字列である必要があります。

例: `"MacIntel"`、`"Win32"`、`"FreeBSD i386"`、`"WebTV OS"`。

> [!NOTE]
> Windows では、64 ビット版の Windows 上で実行していても、最新のブラウザーは `"Win32"` を返します。

## 例

```js
console.log(navigator.platform);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
