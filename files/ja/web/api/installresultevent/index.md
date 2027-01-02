---
title: InstallResultEvent
slug: Web/API/InstallResultEvent
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`InstallResultEvent`** インターフェイスは、ユーザーが {{htmlelement("install")}} ボタンを押すことで開始されたブラウザーの[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) のインストール試行が完了したときに発生するイベントを表します。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("InstallResultEvent.InstallResultEvent", "InstallResultEvent()")}} {{experimental_inline}}
  - : 新しい `InstallResultEvent` オブジェクトインスタンスを生成します。

## インスタンスプロパティ

_このインターフェイスは、親インターフェイスである {{domxref("Event")}} のプロパティも継承しています。_

- {{domxref("InstallResultEvent.result")}} {{ReadOnlyInline}} {{experimental_inline}}
  - : PWA のインストール結果を表す列挙値です。

## 例

### インストールの結果を照会

{{htmlelement("install")}} 要素を使用して、{{domxref("HTMLInstallElement.installresult_event", "installresult")}} イベントリスナーを追加することでインストール結果を確認できます。イベントハンドラー内では、[`switch`](/ja/docs/Web/JavaScript/Reference/Statements/switch) 文を使用して {{domxref("InstallResultEvent.result", "result")}} プロパティを照会し、人間が理解しやすい説明を記録します。

```js-nolint
const installElem = document.querySelector("install");

installElem.addEventListener("installresult", (e) => {
  switch (e.result) {
    case "success":
      console.log("インストールは成功しました。");
      break;
    case "aborted":
      console.log("インストールはユーザーまたはユーザーエージェントによって中止されました。");
      break;
    case "invalid-data":
      console.log(
        "不正なマニフェストや、マニフェスト URL または manifestId の欠落など、データの問題によりインストールに失敗しました。",
      );
      break;
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{htmlelement("install")}}
- {{domxref("HTMLInstallElement")}}
- {{domxref("HTMLInstallElement.installresult_event", "installresult")}} イベント
