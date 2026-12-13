---
title: "SuppressedError: suppressed"
short-title: suppressed
slug: Web/JavaScript/Reference/Global_Objects/SuppressedError/suppressed
page-type: javascript-instance-data-property
browser-compat: javascript.builtins.SuppressedError.suppressed
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`suppressed`** は {{jsxref("SuppressedError")}} インスタンスのデータプロパティで、それを処理している間に新しいエラーが発生したために抑制された元のエラーへの参照を保持します。

## 値

任意の値です。{{jsxref("Error/cause", "cause")}} と同様、通常はそうですが、{{jsxref("Error")}} インスタンスであるとは仮定できません。

{{js_property_attributes(1, 0, 1)}}

## 例

### suppressed の使用

```js
try {
  throw new SuppressedError(
    new Error("新しいエラー"),
    new Error("元のエラー"),
    "Hello",
  );
} catch (e) {
  console.log(e.suppressed); // Error: "元のエラー"
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`SuppressedError` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [制御フローとエラー処理](/ja/docs/Web/JavaScript/Guide/Control_flow_and_error_handling)ガイド
- {{jsxref("SuppressedError")}}
- [`Error`: `cause`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Error/cause)
