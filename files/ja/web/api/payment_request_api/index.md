---
title: 決済リクエスト API
slug: Web/API/Payment_Request_API
l10n:
  sourceCommit: 03e93e0948768ea78474e77a53795698ebca5836
---

{{DefaultAPISidebar("Payment Request API")}}{{securecontext_header}}

**決済リクエスト API** (Payment Request API) は、販売者とユーザーの両方に一貫したユーザー体験を提供します。これは新しい決済方法ではなく、ユーザーが自分の好きな決済方法を選択し、その情報を販売者が利用できるようにするための方法です。

## 概念と利用方法

オンラインショッピングのカート放棄に関連する多くの問題は、チェックアウトフォームの入力が難しく時間がかかり、完了までに複数の手順が必要になることが多いことに起因します。**決済リクエスト API** はオンライン決済の手順を減らし、チェックアウトフォームを不要にできるようにすることを目的としています。決済アプリがユーザーの詳細情報を保存し、その情報を販売者に渡すことで、HTML フォームを使わずにチェックアウトをより利用しやすくします。

決済をリクエストするには、ウェブページは、「購入」ボタンをクリックするなど、決済を開始するユーザー操作に応答して {{domxref("PaymentRequest")}} オブジェクトを作成します。`PaymentRequest` を使用すると、ユーザーが取引を完了するための入力を提供している間、ウェブページでユーザーエージェントと情報を交換できます。

完全なガイドは、[決済リクエスト API の使用](/ja/docs/Web/API/Payment_Request_API/Using_the_Payment_Request_API)を参照してください。

> [!NOTE]
> オリジンをまたぐ {{htmlelement("iframe")}} 要素内では、[`allowpaymentrequest`](/ja/docs/Web/HTML/Reference/Elements/iframe#allowpaymentrequest) 属性が設定されている場合のみ、この API を利用できます。

## インターフェイス

- {{domxref('PaymentAddress')}} {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : 住所情報を含むオブジェクト。例えば、請求先住所や配送先住所に使用されます。
- {{domxref('PaymentRequest')}}
  - : {{Glossary("user agent", "ユーザーエージェント")}}の決済インターフェイスを作成および管理するための API を提供するオブジェクト。
- {{domxref('PaymentRequestUpdateEvent')}}
  - : ユーザーの操作に応じて、ウェブページが決済リクエストの詳細を更新できるようにします。
- {{domxref('PaymentMethodChangeEvent')}}
  - : ユーザーが決済手段を変更することを表します（例 : クレジットカードからデビットカードへの切り替え）。
- {{domxref('PaymentResponse')}}
  - : ユーザーが決済手段を選択し、決済リクエストを承認した後に返されるオブジェクト。
- {{domxref('MerchantValidationEvent')}} {{Deprecated_Inline}}
  - : 販売者（ウェブサイト）が具体的な決済ハンドラー（例えば Apple Pay が使用できるものとして登録されているもの）の使用を許可されていることを検証することを要求するブラウザーを表します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [決済リクエスト API の使用](/ja/docs/Web/API/Payment_Request_API/Using_the_Payment_Request_API)
- [決済処理の概要](/ja/docs/Web/API/Payment_Request_API/Concepts)
- [Introducing the Payment Request API for Apple Pay](https://webkit.org/blog/8182/introducing-the-payment-request-api-for-apple-pay/)
- [Google Pay API PaymentRequest Tutorial](https://developers.google.com/pay/api/web/guides/paymentrequest/tutorial)
- [Samsung Pay Web Payments Integration Guide](https://developer.samsung.com/browser/android/web-payments-integration-guide.html)
- [W3C Payment Request API FAQ](https://github.com/w3c/payment-request-info/wiki/FAQ)
- 権限ポリシーディレクティブ {{httpheader("Permissions-Policy/payment", "payment")}}
