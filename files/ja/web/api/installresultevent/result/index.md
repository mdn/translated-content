---
title: "InstallResultEvent: result プロパティ"
short-title: result
slug: Web/API/InstallResultEvent/result
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`result`** は {{domxref("InstallResultEvent")}} インターフェイスの読み取り専用プロパティで、[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) のインストール結果を表します。

## 値

PWA のインストール結果を表す列挙値です。次の値のいずれかになります。

- `success`
  - : インストールは成功しました。
- `aborted`
  - : ユーザーまたはユーザーエージェントによってインストールが中止されました。
- `invalid-data`
  - : マニフェストの不備や、[`manifest`](/ja/docs/Web/HTML/Reference/Elements/install#manifest) URL または [`manifestId`](/ja/docs/Web/HTML/Reference/Elements/install#manifestid) の欠落などのデータの問題により、インストールに失敗しました。

## 例

例については、{{domxref("InstallResultEvent")}} のメインページを参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLInstallElement.installresult_event", "installresult")}} イベント
