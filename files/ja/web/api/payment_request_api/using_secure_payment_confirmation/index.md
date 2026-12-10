---
title: セキュア決済確認の使用
slug: Web/API/Payment_Request_API/Using_secure_payment_confirmation
l10n:
  sourceCommit: 97b8f99cd4089ed6c02c623ccaeb6b5c3fe134c6
---

{{DefaultAPISidebar("Payment Request API")}}

セキュア決済確認（Secure Payment Confirmation、SPC）は、決済リクエスト API を通じて利用することができ、チェックアウト中に強力な顧客認証を行う仕組みを提供します。これにより、オンライン決済の不正を防ぎます。

## 概要

オンライン決済の不正を防ぐため、口座名義人を認証するのが一般的です。強力な認証は不正のリスクを下げますが、決済手続きの煩雑さによってショッピングカートが放棄される可能性も高まります。そのため、銀行、販売者、決済サービス提供者など、決済エコシステムの関係者は、取引ごとにどの種類・強度の認証を使用するかを決める際、決済額、購入商品、ユーザーの決済履歴、不正が発生した場合に責任を負う当事者、規制要件など、さまざまな要素を考慮します。規制要件には、強力な顧客認証やユーザーの同意の証拠を求める[欧州決済サービス指令第 2 号 (PSD2)](<https://en.wikipedia.org/wiki/Payment_Services_Directive#Revised_Directive_on_Payment_Services_(PSD2)>)<sup>(英語)</sup> などがあります。

強力な認証には、パスワード、SMS によるワンタイムコード、モバイルアプリ、ウェブ認証など、複数の方式が組み合わせて使用されます。それぞれに長所と短所があります。例えば、SMS によるワンタイムコードはユーザーに広く知られていますが、端末が手元にないなどの使いやすさに関する問題や、セキュリティ上の脆弱性が伴うことがあります。ウェブ認証はより高いセキュリティを提供し、主要なすべてのブラウザーと最新のモバイル端末やコンピューターで利用することができます。しかし、ウェブ認証だけでは、ユーザーが決済に同意した証拠を提供することができません。

SPC は、さまざまな決済システムで簡素化された強力な顧客認証 (SCA) を実現し、ユーザーが取引条件に同意したことを暗号学的に証明するために設計されています。この API が呼び出されると、ブラウザーはダイアログに取引情報を表示します。表示される情報は、販売者名、決済手段、決済額、通貨です。例えば、次の画像は Chrome（バージョン M118）の SPC 取引ダイアログです。

![Chrome M118 の SPC 取引ダイアログ](chrome-tx-dialog.png)

"Verify" （検証）を選択すると、ウェブ認証フローが開始します。ユーザーが認証に成功すると（例えば、スマートフォンやノート PC の認証器で生体認証を行うと）、ブラウザーはダイアログに表示したデータを認証器に渡します。認証器はそのデータに署名し、ウェブ認証アサーションの一部として返します。このアサーションを認証依頼者に渡して検証することができます。ブラウザーは表示したデータを認証器に直接渡し、JavaScript コードがそのデータを変更することはできないため、認証依頼者はユーザーが表示された取引データに同意したと高い確信を持つことができます。

このように、SPC はウェブ認証を基盤として、サイトで簡素化された強力な認証を行い、ユーザーの同意を証明する仕組みを提供します。通常、SPC は特定の決済システムの認証フレームワークの一部として使用されます。例えば、SPC は EMV® 3-D Secure（バージョン 2.3.1）と EMV® Secure Remote Commerce（バージョン 1.3）の両方に対応していますが、銀行口座からの直接振込やウォレット決済などの「プッシュ決済」を含む、さまざまな決済方法で動作するように設計されています。

## 決済リクエストの決済手段

セキュア決済確認は、決済リクエスト API の基盤機能を利用します。セキュア決済確認の決済ハンドラーに対する標準化された決済手段識別子は、[`"secure-payment-confirmation"`](/ja/docs/Web/API/Payment_Request_API/Concepts#secure-payment-confirmation) です。

## ウェブ認証拡張機能

セキュア決済確認は、従来のウェブ認証に決済固有の機能を 3 つ追加する [ウェブ認証拡張機能](/ja/docs/Web/API/Web_Authentication_API/WebAuthn_extensions)である [`payment`](/ja/docs/Web/API/Web_Authentication_API/WebAuthn_extensions#payment) を定義します。

1. 認証依頼者が許可すると、認証依頼者以外の主体も、認証依頼者の資格情報を使った決済認証を開始することができます。SPC は認証手順と認証結果の検証を分離します。これにより、販売者（またはオリジンをまたぐ iframe 内の決済サービス提供者）は、リダイレクトでユーザーを別のウェブサイトやモバイルアプリに移動させずに、認証時のユーザー体験を管理することができます。例えば、認証依頼者が銀行の場合、銀行は認証結果を検証することができ、販売者は認証時のユーザー体験を管理することができます。当事者間での資格情報や認証結果のやりとりは、通常、EMV® 3-D Secure など決済システム固有の仕組みを介して行われます。
2. ユーザーが取引とその詳細を認証していることを、ユーザーエージェントが適切に伝えるようにします。その詳細は、認証器が署名するアサーションにも含まれます。
3. iframe に `payment` 権限ポリシーが設定されていれば、オリジンをまたぐ iframe 内で `navigator.credentials.create` を呼び出すことができます。
   **メモ:** この機能は現在 WebAuthn Level 3 の一部であり、代わりに `publickey-credential-create` 権限ポリシーを使用します。対応している環境では、SPC の "payment" 権限に依存せず、こちらを使用することを推奨します。

## 例

### 資格情報の作成

セキュア決済確認で資格情報を作成するには、ウェブ認証と同じ {{domxref("CredentialsContainer.create()", "navigator.credentials.create()")}} 呼び出しを使用しますが、`payment` 拡張機能を指定します。

```js
const publicKey = {
  challenge: Uint8Array.from(randomStringFromServer, (c) => c.charCodeAt(0)),
  rp: {
    name: "Fancy Bank",
  },
  user: {
    // userId は ASCII 文字のみと仮定
    id: Uint8Array.from(userId, (c) => c.charCodeAt(0)),
    name: "jane.doe@example.org",
    displayName: "Jane Doe",
  },
  pubKeyCredParams: [
    {
      type: "public-key",
      alg: -7, // "ES256"
    },
    {
      type: "public-key",
      alg: -257, // "RS256"
    },
  ],
  authenticatorSelection: {
    userVerification: "required",
    residentKey: "required",
    authenticatorAttachment: "platform",
  },
  timeout: 60000, // 1 分
  extensions: {
    payment: {
      isPayment: true,
    },
  },
};
navigator.credentials
  .create({ publicKey })
  .then((newCredentialInfo) => {
    // 新しい資格情報をサーバーに送信して検証・登録。
  })
  .catch((err) => {
    // 適切な認証器がないか、ユーザーが同意しなかった場合。適切に処理。
  });
```

### オリジンをまたぐ iframe での資格情報の作成

SPC では、オリジンをまたぐ iframe 内で資格情報を作成することができます（例: `merchant.com` が `bank.com` の iframe を埋め込む場合）。

このフローでは、取引の一環として、認証依頼者（例: 銀行）が SPC 以外の方法（ワンタイムパスコードなど）で口座名義人を認証します。その後、認証依頼者は、今後の取引を簡略化するため、SPC 資格情報を登録する選択肢をユーザーに提示します。ユーザーは認証依頼者に SPC 資格情報を登録します。

これらの手順を販売者のコンテキスト内（つまり、リダイレクトせずに）で行うには、オリジンをまたぐ iframe に [`payment`](/ja/docs/Web/HTTP/Reference/Headers/Permissions-Policy/payment) 権限ポリシーを設定する必要があります。

例えば、次のようにします。

```html
<!-- 親のオリジンは merchant.com と仮定 -->
<!-- このオリジンをまたぐ iframe 内のスクリプトは、example.org 用の SPC 資格情報を作成できます -->
<iframe src="https://example.org" allow="payment"></iframe>
```

### 決済の認証

任意のオリジンは、他のオリジンで作成されたセキュア決済確認の資格情報をユーザーに検証させるため、`"secure-payment-confirmation"` 決済手段を指定して決済リクエスト API を呼び出すことができます。ブラウザーは、決済通貨や金額、受取人のオリジンなどの取引情報を含む、ネイティブ UI（「取引ダイアログ」）を表示します。

> [!NOTE]
> 決済リクエスト API に従い、オリジンをまたぐ iframe 内で `PaymentRequest` を使用する場合（例: `merchant.com` が `psp.com` の iframe を埋め込み、`psp.com` が `PaymentRequest` を使用する場合）、その iframe に `payment` 権限ポリシーを設定する必要があります。

```js
const request = new PaymentRequest(
  [
    {
      supportedMethods: "secure-payment-confirmation",
      data: {
        // アカウントプロバイダーから取得した資格情報 ID の一覧。
        credentialIds,
        // チャレンジもアカウントプロバイダーから取得。
        challenge: new Uint8Array(randomStringFromServer, (c) =>
          c.charCodeAt(0),
        ),
        instrument: {
          displayName: "Fancy Card ****1234",
          icon: "https://fancybank.com/card-art.png",
        },
        payeeOrigin: "https://merchant.com",
        timeout: 60000, // 1 分
      },
    },
  ],
  {
    total: {
      label: "Total",
      amount: {
        currency: "USD",
        value: "5.00",
      },
    },
  },
);
try {
  // 注意: canMakePayment() は、SPC 呼び出しが有効かどうかを公開情報だけで確認。
  // ユーザーのプライバシー保護のため、渡された資格情報が現在の端末と
  // 一致するかどうかは確認しない。
  const canMakePayment = await request.canMakePayment();
  if (!canMakePayment) {
    throw new Error("Cannot make payment");
  }
  const response = await request.show();
  await response.complete("success");
  // response.details は PublicKeyCredential で、clientDataJSON に
  // 発行銀行が検証する取引データが含まれる。
  // response.details を発行銀行に送信して検証。
} catch (err) {
  // SPC を利用できない場合は、従来のフローに切り替える。
}
```

決済フローを開始する前に、{{domxref('PaymentRequest.securePaymentConfirmationAvailability_static', 'PaymentRequest.securePaymentConfirmationAvailability()')}} 静的メソッドを呼び出して、SPC を利用することができるか確認することができます。例えば、次のとおりです。

```js
async function spcSupport() {
  const support = await PaymentRequest.securePaymentConfirmationAvailability();
  if (support === "available") {
    // SPC 決済フローを開始。
  } else {
    // 従来のフローに切り替え。
  }
}
```

## 仕様書

{{Specifications}}

## 関連情報

- [決済リクエスト API](/ja/docs/Web/API/Payment_Request_API)
- [決済手段識別情報](/ja/docs/Web/API/Payment_Request_API/Concepts#決済手段識別情報)
- [ウェブ認証 API](/ja/docs/Web/API/Web_Authentication_API)
- [セキュア決済確認の解説](https://github.com/w3c/secure-payment-confirmation/blob/main/explainers/secure-payment-confirmation.md)<sup>(英語)</sup>
- [セキュア決済確認の対象範囲](https://github.com/w3c/secure-payment-confirmation/blob/main/scope.md)<sup>(英語)</sup>
- [決済中の SPC フロー図](https://github.com/w3c/wpsig/blob/gh-pages/spc-general.png)<sup>(英語)</sup>
- [セキュア決済確認のテストスイート](https://wpt.fyi/results/secure-payment-confirmation?label=master&label=experimental&aligned)<sup>(英語)</sup>
- [Chrome developer documentation for SPC](https://developer.chrome.com/docs/payments/secure-payment-confirmation)<sup>(英語)</sup>
- [EMV® 3-D Secure (version 2.3)](https://www.emvco.com/emv-technologies/3-d-secure/)<sup>(英語)</sup>
- [EMV® Secure Remote Commerce (version 1.3)](https://www.emvco.com/emv-technologies/secure-remote-commerce/)<sup>(英語)</sup>
