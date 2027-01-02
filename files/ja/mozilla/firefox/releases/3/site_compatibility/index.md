---
title: Firefox 3 のサイト互換性
slug: Mozilla/Firefox/Releases/3/Site_compatibility
l10n:
  sourceCommit: 2591a9b59de88401a2ef0fb7d0b8d0281e3f5376
---

このページでは、ウェブサイトの動作や描画に影響する可能性のある、Gecko 1.8 と Gecko 1.9 の変更点を概説します。

関連情報: [Firefox 3 開発者向けリリースノート](/ja/docs/Mozilla/Firefox/Releases/3)

## イベント

### `load` イベントのキャプチャーフェーズリスナー

Gecko 1.8 では、画像に `load` イベントのキャプチャーフェーズリスナーを設定できませんでした。Gecko 1.9 では、[Firefox バグ 234455](https://bugzil.la/234455) によって修正されました。ただし、`load` イベントをキャプチャーするよう誤ってリスナーを設定しているウェブサイトでは、問題が発生する可能性があります。[WebKit バグ 335251](https://bugzil.la/335251) に関する議論を参照してください。この問題を解決するには、該当するページで `load` イベントのキャプチャーフェーズリスナーを設定しないようにしてください。

例えば、次のコードを:

```js
window.addEventListener("load", yourFunction, true);
```

次のように変更します:

```js
window.addEventListener("load", yourFunction, false);
```

イベントキャプチャーの仕組みについては、[`addEventListener`](/ja/docs/Web/API/EventTarget/addEventListener) を参照してください。

### `preventBubble` の削除

Gecko 1.8 では、イベントのバブリングを止めるために、イベント上の `preventBubble` メソッドを使用できました。Gecko 1.9 では、このメソッドは削除されました。代わりに標準の [`stopPropagation()`](/ja/docs/Web/API/Event/stopPropagation) を使用してください。このメソッドは Gecko 1.8 でも問題なく動作します。この変更は [Firefox バグ 330494](https://bugzil.la/330494) の修正によるものです。[WebKit バグ 105280](https://bugzil.la/105280) も参照してください。

### その他の古いイベント API への対応終了

Gecko 1.9 以降、[`window.captureEvents`](/ja/docs/Web/API/Window/captureEvents)、[`window.releaseEvents`](/ja/docs/Web/API/Window/releaseEvents)、`window.routeEvent` は非推奨とされています。

## DOM

### `WRONG_DOCUMENT_ERR`

外部の文書に属するノードを現在の文書に挿入する前に、[`document.importNode()`](/ja/docs/Web/API/Document/importNode) を使って複製するか、[`document.adoptNode()`](/ja/docs/Web/API/Document/adoptNode) を使って現在の文書に取り込む必要があります。[`Node.ownerDocument`](/ja/docs/Web/API/Node/ownerDocument) に関する問題について詳しくは、[W3C DOM FAQ](https://www.w3.org/DOM/faq.html#ownerdoc)<sup>(英語)</sup>を参照してください。

Firefox は現在このルールを強制していません（Firefox 3 の開発中には一時期強制していましたが、このルールを強制すると多くのサイトで問題が起きるためです）。将来の互換性を高めるため、ウェブ開発者にはコードを修正してこのルールに従うことを推奨します。

## 範囲

### `intersectsNode` の削除

Gecko 1.8 では、ノードが範囲と交差するかどうかを調べるために `intersectsNode` 関数を使用できました。しかし、この関数の返値は分かりにくく、役に立つ場面もほとんどありませんでした。そのため、Gecko 1.9 で削除されました。代わりに、より正確で標準化された [`compareBoundaryPoints`](/ja/docs/Web/API/Range/compareBoundaryPoints) 関数を使用してください。この関数は [Firefox バグ 358073](https://bugzil.la/358073) によって削除されました。

`compareBoundaryPoints` を使う方法については、[`intersectsNode`](/ja/docs/Web/API/Range/intersectsNode) のドキュメントを参照してください。

### `compareNode` の削除

Gecko 1.8 では、ノードが範囲とどのように交差するかを調べるために `compareNode` 関数を使用できました。しかし、この関数の返値は分かりにくく、役に立つ場面もほとんどありませんでした。そのため、Gecko 1.9 で削除されました。代わりに、より正確で標準化された [`compareBoundaryPoints`](/ja/docs/Web/API/Range/compareBoundaryPoints) 関数を使用してください。この関数は [Firefox バグ 358073](https://bugzil.la/358073) によって削除されました。

`compareBoundaryPoints` を使う方法については、[`compareNode`](/ja/docs/Web/API/Range/compareNode) のドキュメントを参照してください。

## HTML

### `<object>` 要素に関する多くのバグを修正

描画する際に、`<object>` 要素と `<embed>` 要素に `type` 属性は不要になりました。JavaScript で `<embed>` の `src` 属性または `<object>` の `data` 属性を変更すると、正しく動作するようになりました。サーバーから `Content-Type` ヘッダーが送信された場合、HTML 仕様に従って `<object>` 要素の `type` 属性より優先されるようになりました（`<embed>` 要素ではこの動作は適用されません）。
