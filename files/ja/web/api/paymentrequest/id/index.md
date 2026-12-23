---
title: "PaymentRequest: id プロパティ"
short-title: id
slug: Web/API/PaymentRequest/id
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

{{securecontext_header}}{{APIRef("Payment Request API")}}

**`id`** は {{domxref("PaymentRequest")}} インターフェイスの読み取り専用プロパティで、特定の {{domxref("PaymentRequest")}} インスタンスに固有の識別子を返します。

{{domxref("PaymentRequest")}} のインスタンスを構築する際に、独自の id を指定することが可能です。指定されなかった場合、ブラウザーは自動的に id 値を UUID に設定します。

## 値

文字列です。

## 例

この例は、{{domxref("PaymentRequest")}} インスタンスに独自の ID を付与する方法を示します。

```js
const details = {
  id: "super-store-order-123-12312",
  total: {
    label: "Total due",
    amount: { currency: "USD", value: "65.00" },
  },
};
const request = new PaymentRequest(methodData, details);
console.log(request.id); // super-store-order-123-12312
```

`id` は、`show()` メソッドから返される {{domxref("PaymentResponse")}} でも利用できますが、こちらでは `requestId` 属性として提供されます。

```js
const response = await request.show();
console.log(response.requestId === request.id);

// シリアライズされた形式でも利用できます
const json = response.toJSON();
console.log(json.requestId, response.requestId, request.id);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
