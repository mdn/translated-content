---
title: "HTTP リクエストの優先度の変更（標準外）"
slug: Mozilla/Firefox/Releases/1.5/Changing_the_priority_of_HTTP_requests
l10n:
  sourceCommit: 594ae0d4ffb6326a9529fe366d30ca633309ee30
---

> [!WARNING]
> この記事で説明する方法は標準外であり、推奨されません。
>
> HTTP 経由でリソースを要求する最善の方法は、[`fetch()`](/ja/docs/Web/API/Window/fetch) を使うことです。これにより、[`priority`](/ja/docs/Web/API/RequestInit#priority) を指定できます。
> また、`fetchpriority` 属性を使って、[`HTMLLinkElement`](/ja/docs/Web/API/HTMLLinkElement/fetchPriority)、[`HTMLIFrameElement`](/ja/docs/Web/API/HTMLIFrameElement)、[`HTMLImageElement`](/ja/docs/Web/API/HTMLImageElement/fetchPriority) 要素（および対応するタグ）の HTTP 優先度を設定することもできます。

HTTP リクエストの優先度を変更するための API が、[Firefox 1.5](/ja/docs/Mozilla/Firefox/Releases/1.5) で追加されました。
それ以前は、リクエストの優先度が異なることを直接指定する方法はありませんでした。
この API は `nsISupportsPriority` で定義されていますが、どのオブジェクトでもこのインターフェイスを実装して優先度の概念を利用できるよう、とても汎用的な定義になっています。
この記事では、このインターフェイスを使って HTTP リクエストの優先度を変更する方法を扱います。

この記事の執筆時点では、HTTP リクエストの優先度を変更しても、接続を試みる順序にしか影響しません。
つまり、サーバーへの接続数が許可されている上限を超える場合にのみ、優先度が効果を持ちます。

この記事の例はすべて、XPCOM を使用した [JavaScript](/ja/docs/Web/JavaScript) で記述されています。

`priority` 属性の値は UNIX の慣習に従い、数値が小さいほど（負の数も含めて）優先度が高くなる点に注意してください。

## nsIChannel から優先度にアクセスする

HTTP リクエストの優先度を変更するには、そのリクエストに使用されている `nsIChannel` にアクセスする必要があります。
既存のチャネルがない場合は、次のように作成できます。

```js
var ios = Components.classes["@mozilla.org/network/io-service;1"].getService(
  Components.interfaces.nsIIOService,
);
var ch = ios.newChannel("https://www.example.com/", null, null);
```

`nsIChannel` を取得したら、次のように優先度にアクセスできます。

```js
if (ch instanceof Components.interfaces.nsISupportsPriority) {
  ch.priority = Components.interfaces.nsISupportsPriority.PRIORITY_LOWEST;
}
```

このインターフェイスには、`PRIORITY_HIGHEST` から `PRIORITY_LOWEST` までの標準的な優先度値がいくつか定義されており、これらを使用できます。

## XMLHttpRequest から nsIChannel を取得する

[JavaScript](/ja/docs/Web/JavaScript) でプログラミングする場合は、HTTP リクエストをより高いレベルで抽象化した [XMLHttpRequest](/ja/docs/Web/API/XMLHttpRequest) を使用するとよいでしょう。
`open` メソッドを呼び出すと、[XMLHttpRequest](/ja/docs/Web/API/XMLHttpRequest) の `channel` メンバーに次のようにアクセスできます。

```js
var req = new XMLHttpRequest();
req.open("GET", "https://www.example.com", false);
if (req.channel instanceof Components.interfaces.nsISupportsPriority) {
  req.channel.priority =
    Components.interfaces.nsISupportsPriority.PRIORITY_LOWEST;
}
req.send(null);
```

> [!NOTE]
> この例では同期型の [XMLHttpRequest](/ja/docs/Web/API/XMLHttpRequest) を使用していますが、実際には使用しないでください。

## 優先度の調整

`nsISupportsPriority` には、利便性のための `adjustPriority` メソッドが含まれています。
リクエストの優先度を一定量だけ変更する場合は、このメソッドを使います。
たとえば、リクエストの現在の優先度を少し上げるには、次のようにします。

```js
// 上記で取得した nsIChannel があるものとする
if (ch instanceof Components.interfaces.nsISupportsPriority) {
  ch.adjustPriority(-1);
}
```

数値が小さいほど優先度が高いため、負の数で調整するとリクエストの優先度が上がります。
