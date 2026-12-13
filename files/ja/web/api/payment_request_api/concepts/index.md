---
title: 決済処理の概要
slug: Web/API/Payment_Request_API/Concepts
l10n:
  sourceCommit: 03e93e0948768ea78474e77a53795698ebca5836
---

{{DefaultAPISidebar("Payment Request API")}}

[決済リクエスト API](/ja/docs/Web/API/Payment_Request_API) により、ウェブサイトやアプリで決済を簡単に処理することができます。この記事では、API がどのように動作し、それぞれの構成要素が何をするのかを説明します。

## 用語

API の動作を詳しく見る前に、知っておくべき用語を確認します。

- 受取人（または販売者）
  - : 決済リクエスト API を通じて金銭を受け取ろうとするウェブサイトまたはアプリの運営者（個人または組織）。
- 支払者
  - : ウェブサイトやアプリを使用して購入する人または組織。支払者は、決済手段に応じて本人確認を行い、決済を承認します。
- 決済手段
  - : クレジットカードやオンライン決済サービスなど、決済を行うための手段。
- 決済手段提供者
  - : 指定された決済手段を用いて決済を行うために必要な技術を提供する組織。例えば、決済にクレジットカードを使用する場合、クレジットカード処理サービスは決済手段提供者となる。
- 決済ハンドラー
  - : 決済を処理するために、特定の決済手段提供者とやり取りするためのコード実装。

決済ハンドラーの中には、**販売者検証**を使用するものがあります。これは、何らかの方法で販売者の身元を検証するプロセスで、通常は暗号学的なチャレンジを使用します。検証が成功すると、販売者はその決済ハンドラーを利用することができます。

## 決済手段識別情報

決済ハンドラーは、**決済手段識別子**によって識別されます。これは決済ハンドラーを一意に識別する文字列です。決済手段識別子には、標準化されたものと、決済処理サービスが自らを識別して決済を処理するために使用する URL があります。

### 決済手段識別子の標準化

標準化された決済手段識別子は、[決済手段レジストリー](https://w3c.github.io/payment-method-id/#registry)に掲載されています。

- `secure-payment-confirmation`
  - : [セキュア決済確認](https://w3c.github.io/secure-payment-confirmation/)<sup>(英語)</sup> の決済手段を識別します。この決済手段の決済リクエストデータは {{domxref("SecurePaymentConfirmationRequest")}} 辞書で定義されています。詳しくは[セキュア決済確認の使用](/ja/docs/Web/API/Payment_Request_API/Using_secure_payment_confirmation)を参照してください。
- `basic-card`
  - : この決済手段識別子は、決済リクエスト API を通じてウェブ上でカード決済を行うために導入されました。[Web Payments Working Group](https://www.w3.org/groups/wg/payments) は、この決済手段を廃止しました。

### URL ベースの決済手段識別子

これらの識別子は通常、決済サービス提供者が導入や統合の際に提示します。サービスの詳細、API のバージョン、通信技術によって大きく異なることがあります。開発者は通常、自分で識別子を探すのではなく、選択した決済サービス提供者のドキュメントで確認します。

- `https://apple.com/apple-pay`
  - : [Apple Pay](https://www.apple.com/apple-pay/) を使用して決済します。この決済手段は、主に対応する Apple 製端末上の Safari で利用することができます。
- `https://google.com/pay`
  - : [Google Pay](https://pay.google.com/payments/home/) を使用して決済します。対応状況は Payment Handler API を実装しているブラウザーに依存します（現時点では主に Chromium ベースのブラウザー）。

## 決済ハンドラーの機能

{{Glossary("user agent", "ユーザーエージェント")}} は、特定の種類の決済に組み込みで対応する場合があります。さらに、[ウェブベースの決済ハンドラー API](https://w3c.github.io/web-based-payment-handler/) を使用すると、これに対応するブラウザーで追加の決済手段提供者にも対応することができます。いずれの場合も、決済ハンドラーは以下の責任を負います。

1. **決済が可能かどうか確認する。** 使用可能な条件は、決済手段やユーザーの決済リクエストによって異なります。例えば、支払先が受け入れていないクレジットカードをユーザーが使用すると、決済を完了することができません。
2. **決済ハンドラーが販売者検証に対応している場合、ユーザーエージェントからの販売者検証リクエストに対応する。** 詳しくは[販売者検証](#販売者検証)を参照してください。
3. **ユーザーから指定された情報が、有効な取引につながるかどうかを確認する。** その結果、トランザクションを処理するために必要な情報を格納した決済手段固有のオブジェクトが生成され、返されます。

## 販売者検証

決済ハンドラーの中には、販売者検証を使用するものがあります。これは、何らかの方法で販売者の身元を検証するプロセスで、通常は暗号学的なチャレンジを使用します。販売者が検証に成功しなかった場合、その販売者は決済ハンドラーを使用することができません。

正確な検証技術は決済ハンドラーによって異なり、販売者検証は完全に任意です。最終的に、ウェブサイトやアプリが行うのは、販売者の検証キーを取得してイベントの {{domxref("MerchantValidationEvent.complete", "complete()")}} メソッドに渡すことだけです。

```js
paymentRequest.onmerchantvalidation = (event) => {
  event.complete(fetchValidationData(event.validationURL));
};
```

この例では、`fetchValidationData()` は、`validationURL` で指定されたアドレスから決済ハンドラー固有の識別情報を取得する関数です。通常、クライアントは `validationURL` に直接アクセスしないためです。

その後、このデータ（または取得したデータで履行される {{jsxref("Promise")}}）を `complete()` に渡して決済ハンドラーに送ることで、決済ハンドラーは対応するアルゴリズムやその他のデータを使用して、販売者にその決済ハンドラーの利用資格があるかを確認します。

したがって重要なのは、{{Glossary("user agent", "ユーザーエージェント")}}自身が決済ハンドラーを実装していなければ、{{domxref("PaymentRequest.merchantvalidation_event", "merchantvalidation")}} イベントを送信しないということです。例えば、Safari は Apple Pay に対応しているので、Apple Pay の決済ハンドラーはこのイベントを利用してクライアントに `merchantvalidation` を送信し、サーバーの検証データを取得するよう指示します。その後、クライアントは `complete()` を呼び出してデータを決済ハンドラーに渡し、Apple Pay で販売者への支払いが成立することを確認します。

## 仕様書

{{Specifications}}

## 関連情報

- [決済リクエスト API](/ja/docs/Web/API/Payment_Request_API)
- [決済リクエスト API の使用](/ja/docs/Web/API/Payment_Request_API/Using_the_Payment_Request_API)
- [Introducing the Payment Request API for Apple Pay](https://webkit.org/blog/8182/introducing-the-payment-request-api-for-apple-pay/)
- [Google Pay API PaymentRequest Tutorial](https://developers.google.com/pay/api/web/guides/paymentrequest/tutorial)
- [Android Payment Apps Developers Guide](https://web.dev/articles/android-payment-apps-developers-guide)
- [Samsung Internet Web Payments Integration Guide](https://developer.samsung.com/browser/android/web-payments-integration-guide.html)
