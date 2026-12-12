---
title: Firefox 5 用アドオンの更新
slug: Mozilla/Firefox/Releases/5/Updating_add-ons
l10n:
  sourceCommit: 21ed9a1338b207e8a39064583c19d9f720235235
---

この記事では、アドオンが Firefox 5 で正しく動作するようにするために必要となる可能性がある変更の概要を説明します。Firefox 5 における開発者向けの変更の完全な一覧は、[Firefox 5 開発者向け情報](/ja/docs/Mozilla/Firefox/Releases/5)にあります。

## 何かする必要があるか

アドオンが [addons.mozilla.org](https://addons.mozilla.org/en-US/firefox/) (AMO) で配布されている場合は、自動互換性検証ツールによって検査されています。Firefox 5 で変更された API を使用せず、バイナリーコンポーネント（Firefox のメジャーリリースごとに再コンパイルする必要があります）を持たないアドオンは、Firefox 5 で動作することを示すように AMO 上で自動的に更新されています。

そのため、まず AMO を訪問し、アドオンに何らかの作業が必要かどうかを確認してください。

> [!NOTE]
> アドオンが自動的に更新された場合でも、Firefox 5 でテストしてください。自動的には検出されない可能性がある特殊なケースもあります。

変更が必要であることを確認したら、このページに戻って続きを読んでください。

## ユーザーインターフェイスに関する変更

開発サイクルが短かったため（迅速なリリースサイクルの中でも、Firefox 5 は時期的な理由で特に短いスケジュールでした）、Firefox 5 では UI に関する変更はほとんどありません。

### UI の言語の判定

以前は、DOM の {{ domxref("Navigator.language", "window.navigator.language") }} プロパティに Firefox のユーザーインターフェイスの言語が反映されていました。現在はそうではなく、現在の文書の `Accept-Language` ヘッダーの値が反映されます。UI の言語を検出する必要がある場合は、代わりに `general.useragent.locale` 設定の値を確認してください。

## DOM の変更

{{domxref("Window.setTimeout()")}}、{{domxref("WorkerGlobalScope.setTimeout()")}}、{{domxref("Window.setInterval()")}}、{{domxref("WorkerGlobalScope.setInterval()")}} の動作が変更されました。許容される最小時間が変更され、[状況に応じて異なります](/ja/docs/Web/API/Window/setTimeout#待ち時間が指定値より長い理由)。さらに、アクティブでないタブ（ユーザーが現在見ていないタブ）では、タイムアウトとインターバルは 1 秒に 1 回に制限されます。

## JavaScript の変更

次のキーワードは、[厳格モード](/ja/docs/Web/JavaScript/Reference/Strict_mode)でない場合でも JavaScript の予約語になりました。

- `class`
- `enum`
- `export`
- `extends`
- `import`
- `super`

これらのキーワードを、オブジェクトのプロパティ名を含め、コード内のどこでも使用しないでください。

> [!NOTE]
> これは、AMO の自動更新ツールで常に検出されるとは限らない問題の一つです。そのため、アドオンが自動的に更新されたにもかかわらず正常に動作しない場合は、コード内でこれらのキーワードが使用されていないか確認してください。

## インターフェイスの変更

起動時に `nsICertOverrideService` などの特定のサービスをインスタンス化すると、Firefox が使用できなくなることがあります（[Firefox バグ 650858](https://bugzil.la/650858)）。これは `load` イベントが発生する前にサービスをインスタンス化しようとした場合にのみ発生します。

これを修正するには、これらのサービスのインスタンス化を `load` イベントハンドラー内に移動してください。

```js
var MyObject = {
  comp: null,
  init() {
    this.comp = Components.classes["…"].getService(/* … */);
  },
  // …
};
window.addEventListener(
  "load",
  function () {
    MyObject.init();
  },
  false,
);
```

もちろん、よりよい解決策は、パフォーマンスのベストプラクティスに従い、サービスが必要になるまでインスタンス化しないことです。

## 関連情報

- [Firefox 5 開発者向け情報](/ja/docs/Mozilla/Firefox/Releases/5)
