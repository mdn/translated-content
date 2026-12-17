---
title: "Navigator: onLine プロパティ"
short-title: onLine
slug: Web/API/Navigator/onLine
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{ApiRef("HTML DOM")}}

**`onLine`** は {{domxref("Navigator")}} インターフェイスの読み取り専用プロパティで、端末がネットワークに接続されているかどうかを返します。`true` はオンライン、`false` はオフラインを意味します。ブラウザーがネットワーク接続を確認した後、通常はユーザーがリンクをたどったときやスクリプトがリモートページを要求したときに、プロパティの値が変化します。例えば、インターネット接続が切断された直後にユーザーがリンクをクリックした場合、このプロパティは `false` を返します。値が変化すると、`window` 上で [`online`](/ja/docs/Web/API/Window/online_event) イベントまたは [`offline`](/ja/docs/Web/API/Window/offline_event) イベントが発生します。

ブラウザーやオペレーティングシステムは、端末がオンラインかどうかを判断するために、異なるヒューリスティックを利用しています。一般に、LAN に接続されている場合は、LAN がインターネットに接続されていなくてもオンラインとみなされます。例えば、コンピューターが常に「接続中」の仮想イーサネットアダプターを持つ仮想化ソフトウェアを実行している場合があります。Windows では、Microsoft のホームサーバーに到達できるかどうかでオンライン状態が判定されますが、コンピューターがインターネットに接続できても、ファイアウォールや VPN によってブロックされることがあります。したがって、このプロパティは本質的に信頼性が低く、オンライン状態に基づいて機能を無効化せず、ユーザーがオフラインに見える可能性がある場合にヒントだけを提供するべきです。

## 値

論理値です。

## 例

### 基本的な使い方

オンラインであるかを確認するには、以下の例のように `window.navigator.onLine` を確認します。

```js
if (navigator.onLine) {
  console.log("online");
} else {
  console.log("offline");
}
```

ブラウザーが `navigator.onLine` に対応していない場合、上記の例は常に `false` または `undefined`になります。

### ネットワーク状態の変化の待ち受け

ネットワーク接続状態の変化を確認するには、以下の例のように [`addEventListener`](/ja/docs/Web/API/EventTarget/addEventListener) を使用して、 `window.online` および `window.offline` を待ち受けします。

```js
window.addEventListener("offline", (e) => {
  console.log("offline");
});

window.addEventListener("online", (e) => {
  console.log("online");
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
