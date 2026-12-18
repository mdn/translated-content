---
title: HTMLInstallElement
slug: Web/API/HTMLInstallElement
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`HTMLInstallElement`** は [HTML DOM API](/ja/docs/Web/API/HTML_DOM_API) のインターフェイスで、{{htmlelement("install")}} 要素を表し、そのプロパティとイベントへのアクセスを提供します。`<install>` 要素は、ボタンが押されたときにブラウザーに[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) のインストールを指示するボタンを作成します。

{{InheritanceDiagram}}

## インスタンスプロパティ

_親インターフェイスである {{domxref("HTMLElement")}} から継承したプロパティもあります。_

- {{domxref("HTMLInstallElement.invalidReason", "invalidReason")}} {{readonlyinline}} {{experimental_inline}}
  - : `<install>` 要素が無効である理由を表す列挙値。
- {{domxref("HTMLInstallElement.isValid", "isValid")}} {{readonlyinline}} {{experimental_inline}}
  - : `<install>` 要素が有効か無効かを示す論理値。
- {{domxref("HTMLInstallElement.manifest", "manifest")}} {{experimental_inline}}
  - : インストールするアプリを定義する[ウェブアプリマニフェスト](/ja/docs/Web/Progressive_web_apps/Manifest)の URL を表す文字列です。関連付けられた `<install>` 要素の [`manifest`](/ja/docs/Web/HTML/Reference/Elements/install#manifest) 属性の値を反映します。
- {{domxref("HTMLInstallElement.manifestId", "manifestId")}} {{experimental_inline}}
  - : インストールする PWA の ID を表す文字列です。関連付けられた `<install>` 要素の [`manifestId`](/ja/docs/Web/HTML/Reference/Elements/install#manifestid) 属性の値を反映します。

## インスタンスメソッド

_親インターフェイスである {{domxref("HTMLElement")}} から継承したプロパティがあります。_

## イベント

_親インターフェイスである {{domxref("HTMLElement")}} から継承したイベントもあります。_

- {{domxref("HTMLInstallElement.installresult_event", "installresult")}} {{experimental_inline}}
  - : {{htmlelement("install")}} 要素を使用して開始された PWA のインストール試行が完了したときに発生します。インストールが成功したかどうかを報告するために使用できます。
- {{domxref("HTMLInstallElement.validationstatuschange_event", "validationstatuschange")}} {{experimental_inline}}
  - : {{htmlelement("install")}} 要素の検証状態が変化するたびに発生します。この変化は、{{domxref("HTMLInstallElement.invalidReason", "invalidReason")}} プロパティの変化に反映されます。また、要素が有効または無効になった場合は、{{domxref("HTMLInstallElement.isValid", "isValid")}} プロパティの変化にも反映されます。

## 解説

`HTMLInstallElement` インターフェイスは、ユーザーの端末に[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) をインストールするボタンを作成する {{htmlelement("install")}} 要素を表します。このボタンは、ブラウザー内蔵のインストール機能より一貫性があり、柔軟性が高く、発見しやすいものです。

{{domxref("HTMLInstallElement.installresult_event", "installresult")}} イベントを待ち受けし、イベントオブジェクトの {{domxref("InstallResultEvent.result", "result")}} プロパティを問い合わせることで、インストールが成功したかどうかを確認することができます。

{{htmlelement("install")}} 要素が無効になった場合（[無効化とブロック](/ja/docs/Web/HTML/Guides/Permission_elements#検証とブロック)を参照）、機能しなくなります。{{domxref("HTMLInstallElement.isValid")}} プロパティを問い合わせることで無効かどうかを確認することができます。また、{{domxref("HTMLInstallElement.invalidReason")}} プロパティを通じて無効である理由を知ることもできます。

## 例

他の[PWA インストールデモ](https://mdn.github.io/pwa-examples/install-demos/)も参照してください。

### 基本的な使い方

PWA のランディングページに `<install>` 要素が記載されている場合です。

```html
<install></install>
```

要素への参照を取得して、そのプロパティにアクセスできます。

```js
const installElem = document.querySelector("install");
console.log(installElem.manifestId);
console.log(installElem.manifest);
console.log(installElem.isValid);
console.log(installElem.invalidReason);
```

インストールボタンが押されたときのインストールの成否を追跡する場合、{{domxref("HTMLInstallElement.installresult_event", "installresult")}} イベントリスナーを追加し、イベントオブジェクトの {{domxref("InstallResultEvent.result", "result")}} プロパティを問い合わせます。

```js
installElem.addEventListener("installresult", (e) => {
  console.log(`Install result: ${e.result}`);
});
```

{{domxref("HTMLInstallElement.validationstatuschange_event", "validationstatuschange")}} イベントリスナーを使用して、`<install>` 要素の検証状態の変化を問い合わせることもできます。

```js
installElem.addEventListener("validationstatuschange", (e) => {
  console.log(e);
  console.log(installElem.isValid);
  if (!installElem.isValid) {
    console.log(installElem.invalidReason);
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{htmlelement("install")}} 要素
- [PWA からインストールを起動する](/ja/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt)
- [PWA をインストール可能にする](/ja/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- [ウェブアプリのインストールとアンインストール](/ja/docs/Web/Progressive_web_apps/Guides/Installing)
