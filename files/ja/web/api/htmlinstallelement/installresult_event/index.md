---
title: "HTMLInstallElement: installresult イベント"
short-title: installresult
slug: Web/API/HTMLInstallElement/installresult_event
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`installresult`** は {{domxref("HTMLInstallElement")}} インターフェイスのイベントで、{{htmlelement("install")}} 要素を使用して開始された[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) のインストール試行が完了したときに発生します。インストール試行が成功したかどうかを報告するために使用できます。

## 構文

イベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用するか、イベントハンドラープロパティを設定してください。

```js-nolint
addEventListener("installresult", (event) => { })

oninstallresult = (event) => { }
```

## イベント型

{{domxref("InstallResultEvent")}} です。

## 例

### `installresult` を使用してインストールの状態を報告

PWA のランディングページに `<install>` 要素が記載されている場合:

```html
<install></install>
```

インストールボタンが押されたときのインストールの成否は、`installresult` イベントリスナーを使用し、イベントオブジェクトの {{domxref("InstallResultEvent.result", "result")}} プロパティを照会することで追跡できます。

```js
const installElem = document.querySelector("install");

installElem.addEventListener("installresult", (e) => {
  console.log(`Install result: ${e.result}`);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{htmlelement("install")}} 要素
