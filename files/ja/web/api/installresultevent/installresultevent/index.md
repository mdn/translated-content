---
title: "InstallResultEvent: InstallResultEvent() コンストラクター"
short-title: InstallResultEvent()
slug: Web/API/InstallResultEvent/InstallResultEvent
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`InstallResultEvent()`** コンストラクターは、新しい {{domxref("InstallResultEvent")}} オブジェクトインスタンスを生成します。

> [!NOTE]
> ウェブ開発者がこのコンストラクターを呼び出す必要があることは通常ありません。ブラウザーが {{domxref("HTMLInstallElement.installresult_event", "installresult")}} イベントを発生させるときに、これらのオブジェクトを自身で生成します。

## 構文

```js-nolint
new InstallResultEvent(type, init)
```

### 引数

- `type`
  - : イベント名を持つ文字列です。
    大文字と小文字を区別し、ブラウザーは `installresult` に設定します。
- `init` {{optional_inline}}
  - : オブジェクトで、{{domxref("Event/Event", "Event()")}} に定義されたプロパティに加えて、次のプロパティがあります。
    - `result` {{optional_inline}}
      - : [プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) のインストール結果を表す列挙値です。

### 返値

新しい {{domxref("InstallResultEvent")}} オブジェクトです。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{htmlelement("install")}}
- {{domxref("HTMLInstallElement")}}
- {{domxref("HTMLInstallElement.installresult_event", "installresult")}} イベント
