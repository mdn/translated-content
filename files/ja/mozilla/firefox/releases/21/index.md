---
title: Firefox 21 開発者向けリリースノート
short-title: Firefox 21
slug: Mozilla/Firefox/Releases/21
l10n:
  sourceCommit: 56f3d7018159127dbe92842413fb45d0aa7e8193
---

Firefox 21 は、米国時間 2013 年 5 月 14 日にリリースされました。この記事では、ウェブ開発者だけでなく Firefox と Gecko の開発者、アドオン開発者にも役立つ主な変更点を紹介します。

## ウェブ開発者向けの変更点一覧

### HTML

- `scoped` 属性を {{HTMLElement("style")}} 要素に追加しました。これにより、文書の他の部分から隔離されたスタイルを含められます。このようなスタイルは、Firefox 20 で導入された {{cssxref(":scope")}} CSS 擬似クラスを使って選択できます ([Firefox バグ 508725](https://bugzil.la/508725))。
- 新たな HTML 要素 {{HTMLElement("main")}} を実装しました ([Firefox バグ 820508](https://bugzil.la/820508))。

### JavaScript

- 古い JavaScript 拡張である ECMAScript for XML (E4X) を削除しました。これは Gecko だけで実装されており、広く普及することはありませんでした ([Firefox バグ 788293](https://bugzil.la/788293))。
- [parseInt](/ja/docs/Web/JavaScript/Reference/Global_Objects/parseInt) は、先頭が "0" の文字列を 8 進数として扱わなくなりました ([Firefox バグ 786135](https://bugzil.la/786135))。

### CSS

- {{cssxref("user-select", "-moz-user-select")}} の値 `none` は、値 `-moz-none` と同じ動作になりました。Gecko が WebKit (Chrome, Safari)、Presto (Opera)、Trident (Internet Explorer) に合わせています ([Firefox バグ 816298](https://bugzil.la/816298))。
- XHTML コンテンツで {{cssxref("hyphens", "-moz-hyphens")}} の値 `auto` は、言語が明示的に宣言されていないときに誤ったハイフネーションルールを適用していましたが、[Firefox バグ 702121](https://bugzil.la/702121) で修正されました。
- CSS {{cssxref("-moz-orient")}} プロパティに値 `auto` を追加しました。値 `auto` は {{HTMLElement("meter")}} や {{HTMLElement("progress")}} に適用されたときに、`horizontal` と同等です ([Firefox バグ 835883](https://bugzil.la/835883))。
- Windows 7 以前の Windows でメディアクエリー `-moz-windows-glass` が追加されました ([Firefox バグ 816803](https://bugzil.la/816803))。

### DOM

- {{domxref("RTCPeerConnection")}} を `MozRTCPeerConnection` として既定で有効にしました。必要に応じて `media.peerconnection.enabled` を `false` に設定すると、無効にできます ([Firefox バグ 796463](https://bugzil.la/796463))。
- {{domxref("window.location")}} に `origin` プロパティを追加しました ([Firefox バグ 828261](https://bugzil.la/828261))。
- `<input type="time">` 向けに `valueAsDate` メソッドと `valueAsNumber` メソッドを追加しました ([Firefox バグ 781570](https://bugzil.la/781570))。
- `<input type="time">` に `min` 属性と `max` 属性が適用されるようになりました ([Firefox バグ 781572](https://bugzil.la/781572))。
- 音量制御用の新しい `keyCode` 値に対応しました ([Firefox バグ 674739](https://bugzil.la/674739))。
- AS/400 などの古いキーボード配列用の新しい `keyCode` 値に、Windows および Linux で対応しました ([Firefox バグ 833719](https://bugzil.la/833719))。
- Windows の OEM 固有キーに対応するさまざまな `keyCode` 値を再びサポートしました ([Firefox バグ 833719](https://bugzil.la/833719))。
- 関数 [`window.crypto.getRandomValues`](/ja/docs/Web/API/Crypto/getRandomValues) を実装しました ([Firefox バグ 440046](https://bugzil.la/440046))。
- 非標準のメソッド `NodeIterator.expandEntityReferences()` と `TreeWalker.expandEntityReferences()` を削除しました ([Firefox バグ 672190](https://bugzil.la/672190))。
- CSSOM: 仕様変更に合わせて、`CSSKeyframesRule.insertRule()` を削除し、代わりに {{domxref("CSSKeyframesRule.appendRule()")}} を使用するようになりました ([Firefox バグ 841896](https://bugzil.la/841896))。
- CSSOM: {{domxref("CSSStyleSheet.insertRule")}} の引数に複数のルールが含まれている場合、`SYNTAX_ERR` を含む {{domxref("DOMException")}} がスローされるようになりました ([Firefox バグ 765599](https://bugzil.la/765599))。
- 同じヘッダーに対して [`XMLHttpRequest.setRequestHeader()`](/ja/docs/Web/API/XMLHttpRequest/setRequestHeader) を繰り返し設定すると、これまでは最後に指定した値が使われていました。仕様に合わせて動作が変更され、値が正しく結合されるようになりました ([Firefox バグ 819051](https://bugzil.la/819051))。

### SVG

- [`paint-order`](/ja/docs/Web/SVG/Reference/Attribute/paint-order) 属性を実装しました ([Firefox バグ 828805](https://bugzil.la/828805))。
- `svg.smil.enabled` 設定を削除しました。SMIL は常に有効です ([Firefox バグ 835030](https://bugzil.la/835030))。

### ネットワーク

- 勧告候補となった CSP 1.0 仕様に合わせて、CSP の実装を更新し続けています。
  - 実験的な `X-Content-Security-Policy` に加えて、仕様に準拠した `Content-Security-Policy` HTTP ヘッダーに対応しました ([Firefox バグ 783049](https://bugzil.la/783049))。
    > [!NOTE]
    > この新しいヘッダーのパッチは Firefox 21 に導入されましたが、ビルドでは無効です ([Firefox バグ 842657](https://bugzil.la/842657))。

### ワーカー

- {{domxref("URL.createObjectURL_static", "URL.createObjectURL()")}} 関数と {{domxref("URL.revokeObjectURL_static", "URL.revokeObjectURL()")}} 関数が、[Worker で利用可能な関数](/ja/docs/Web/API/Web_Workers_API/Functions_and_classes_available_to_workers)に加わりました。

## アドオン開発者と Mozilla 開発者向けの変更点

- FUEL アプリケーションは Livemarks サービスを利用できません ([Firefox バグ 834492](https://bugzil.la/834492))。Livemarks サービスは非推奨となって段階的に廃止され、新しい非同期インターフェイスに置き換えられます。
- `resource:///modules/` と `resource://gre/modules/` は同一ではなくなりました ([Firefox バグ 755724](https://bugzil.la/755724))。これは Metro 版 Firefox の開発に伴う変更です。`resource:///modules/` を使ってモジュールを読み込んでいる場合は、代わりに `resource://gre/modules/` を使う必要があるか確認してください。また、一部のモジュールが Firefox から Toolkit に移動しました（[Firefox バグ 840287](https://bugzil.la/840287) と [Firefox バグ 811548](https://bugzil.la/811548) で、`NewTabUtils.jsm` とサムネイルモジュールがそれぞれ移動しました）。
- Add-on SDK が Firefox に組み込まれました ([Firefox バグ 731779](https://bugzil.la/731779))。
- History API では、多数の非推奨 API が削除されました:
  - `mozIAsyncFavicons` で置き換え:
    - `nsIFaviconService::setFaviconUrlForPage`
    - `nsIFaviconService::setFaviconData`
    - `nsIFaviconService::getFaviconData`
    - `nsIFaviconService::getFaviconForPage`
    - `nsIFaviconService::setAndLoadFaviconForPage`
    - `nsIFaviconService::getFaviconImageForPage`
    - `nsIFaviconService::getFaviconDataAsDataURL`

  - `mozIAsyncLivemarks` で置き換え:
    - `nsILivemarkService::*`
    - `PlacesUtils.itemIsLivemark`
    - `PlacesUtils.nodeIsLivemarkContainer`
    - `PlacesUtils.nodeIsLivemarkItem`

  - 第三引数のみ削除:
    - `PlacesUIUtils.showBookmarkDialog`

  - Places では実装されなくなったため、代わりに `mozIAsyncHistory` を使用してください:
    - `nsIGlobalHistory2::addURI`
    - `nsIGlobalHistory2::isVisited`
    - `nsIGlobalHistory2::setPageTitle`

  - 不要になりましたので、`onDeleteURI` または `onItemRemoved` を使用してください:
    - `nsINavHistoryObserver::OnBeforeDeleteURI`
    - `nsINavBookmarkObserver::OnBeforeItemRemoved`

  - 正しく実装されていませんでした:
    - `nsINavHistoryFullVisitResultNode`

  - 非推奨であり、代わりに `mozIAsyncHistory::updatePlaces` を使用してください:
    - `nsINavHistoryService::AddVisit`

- 壊れやすいハックを使わずに HTTP チャネルをリダイレクトできるよう、`nsIHttpChannel.redirectTo` を追加しました。

## 関連情報

- [Firefox 21 リリースノート](https://website-archive.mozilla.org/www.mozilla.org/firefox_releasenotes/en-us/firefox/21.0/releasenotes/)
- [Firefox 21 アドオン互換性情報](https://blog.mozilla.org/addons/2013/04/26/compatibility-for-firefox-21/)
