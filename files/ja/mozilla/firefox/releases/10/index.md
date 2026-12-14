---
title: Firefox 10 開発者向けリリースノート
short-title: Firefox 10
slug: Mozilla/Firefox/Releases/10
l10n:
  sourceCommit: a23122d0e86fb376234614beb5b350b217068054
---

Firefox 10 は米国時間 2012 年 1 月 31 日にリリースされました。この記事はウェブ開発者とアドオン開発者向けに、今回のリリースにおける新機能と修正された重要なバグについての情報とより詳細なドキュメントへのリンクをまとめています。

> [!NOTE]
> Firefox 10 は、2 桁の数値で表記される最初のリリースです。これにより、一部の UserAgent 検出スクリプトで問題が発生するおそれがあります。そのようなスクリプトや、ページに埋め込まれているサードパーティのソフトウェア（ライブラリーなど）で UserAgent 検出を行っているものの確認を行うようにしてください。この点に関する詳細情報は、hack.mozilla.org の記事 [Firefox goes 2-digit article on](https://hacks.mozilla.org/2012/01/firefox-goes-2-digit-time-to-check-your-ua-sniffing-scripts/) をご覧ください。

## ウェブ開発者向けの変更点一覧

### HTML

- 方向が異なるテキストの部分を分離することを可能にする、HTML5 の {{ HTMLElement("bdi") }} (bi-directional isolation) 要素が実装されました。これは、既知の方向のテキスト内に未知の方向のテキスト（例えばデータベースから取り出したテキストで、方向が異なる可能性がある）を表示する場合に特に有用です。
- [`href`](/ja/docs/Web/HTML/Reference/Elements/a#href) 属性に、ページ先頭へのリンクを作成するための断片 "top" を指定可能になりました。これは過去に動作していてその後一時的に削除されていましたが、HTML5 仕様書との互換性のため再び動作するようになりました。例: `<a href="#top">Return to top of page</a>`.

### JavaScript

- `WeakMap.set()` メソッドの返値はそれ自身から `undefined` に替わりました。
- Firefox 7 以降で正規表現のハンドリングに関する不具合がありましたが、修正されました。詳しくは [Firefox バグ 683838](https://bugzil.la/683838) をご覧ください。
- [ECMAScript 5 の厳格モード](/ja/docs/Web/JavaScript/Reference/Strict_mode) （すなわち、`"use strict;"` 以降）では、E4X (ECMAScript for XML) の構文を使用できなくなりました。

### DOM

#### DOM3 Events

- DOM イベントの [`event.stopImmediatePropagation`](/ja/docs/Web/API/Event/stopImmediatePropagation) メソッドが実装されました。
- マウスイベントの `mouseenter` および `mouseleave` が実装されました。

#### DOM4

- DOM4 仕様書で非推奨とされたため、{{ domxref("document.xmlVersion") }} 属性（読み取りのみ可能で、設定は不可）が削除されました。{{ domxref("document.xmlVersion") }} の記事では、このプロパティを使用せずに ドキュメントが HTML か XML かを判断する方法を提案しています。
- DOM4 仕様書で非推奨とされたため、`document.xmlStandalone` 属性が削除されました。
- DOM4 仕様書で非推奨とされたため、{{ domxref("document.xmlEncoding") }} 属性が削除されました。
- DOM4 仕様書で非推奨とされたため、`text.isElementContentWhiteSpace` 属性が削除されました。
- DOM4 仕様書で非推奨とされたため、`text.replaceWholeText` メソッドが削除されました。
- DOM4 仕様書で非推奨とされたため、{{ domxref("node.isSameNode") }} メソッドが削除されました。`node1.isSameNode(node2)` に代わり、`===` 演算子を使用できます。例: `node1 === node2`

#### ページ可視性 API

- [ページ可視性 API](/ja/docs/Web/API/Page_Visibility_API) が実装されました (接頭辞が付加されています): `document.mozHidden`、`document.mozVisibilityState` が利用可能であり、また状態が変更されると `mozvisibilitychanged` イベントが送信されます。

#### 全画面 API

- {{ domxref("Document/fullscreenEnabled", "document.fullscreenEnabled") }} のサポートが追加されました。
- `:-moz-full-screen-ancestor` プロパティが追加されました。これは全画面モードになっている要素の祖先要素に対して一致します。

#### バッテリー API

- `navigator.mozBattery` の実験的なサポートが追加されました (設定 `dom.battery.enabled` を `true` にすることで有効になります。また、Firefox 11 からはデフォルトで有効になる予定です)。

#### Canvas

- [`createPattern()`](/ja/docs/Web/API/CanvasRenderingContext2D/createPattern) メソッドは、サイズが 0 の canvas が指定された場合に例外が発生するようになりました。
- 仕様書に準拠するため、[`putImageData()`](/ja/docs/Web/API/CanvasRenderingContext2D/putImageData) の数値引数のいずれかに有限値でない値を与えたときに例外が発生するのではなく、値を無視するようになりました。

#### WebGL

- Firefox 10 で、[`OES_standard_derivatives`](https://registry.khronos.org/webgl/extensions/OES_standard_derivatives/) 拡張がサポートされました。
- 完全な開発環境上で、最低限のサポートにとどまるデバイスとの WebGL コードの互換性を確認するために役立つ [新たな設定項目](/ja/docs/Web/API/WebGL_API#webgl_debugging_and_testing) が追加されました。

#### Web Workers

- [Workers](/ja/docs/Web/API/Web_Workers_API/Functions_and_classes_available_to_workers) 内で `XMLHttpRequest.responseType` 属性および `XMLHttpRequest.response` 属性が利用可能になりました。
- [`Worker()`](/ja/docs/Web/API/Worker/Worker) コンストラクターが [データ URL](/ja/docs/Web/URI/Reference/Schemes/data) を受け入れるようになりました。

#### IndexedDB

IndexedDB を最新のドラフト仕様に更新するための大きな進展がありました。この努力は Firefox 11 でも続くでしょう。

- [`IDBIndex.count()`](/ja/docs/Web/API/IDBIndex/count) メソッドおよび [`IDBObjectStore.count()`](/ja/docs/Web/API/IDBObjectStore/count) メソッドが追加されました。
- [`IDBCursor.advance()`](/ja/docs/Web/API/IDBCursor/advance) メソッドが追加されました。
- [`IDBObjectStore.createIndex()`](/ja/docs/Web/API/IDBObjectStore/createIndex) および [`IDBDatabase.createObjectStore()`](/ja/docs/Web/API/IDBDatabase/createObjectStore) で未知のオプション引数が渡されたとき、Gecko は例外を発生させるのではなくそれを無視するようになりました。
- [`IDBTransaction.abort()`](/ja/docs/Web/API/IDBTransaction/abort) が呼び出されると、待機状態にあるすべての [`IDBRequest`](/ja/docs/Web/API/IDBRequest) は `errorCode` を `ABORT_ERROR` に設定します。
- [`IDBObjectStore.delete()`](/ja/docs/Web/API/IDBObjectStore/delete) メソッドおよび [`IDBCursor.delete()`](/ja/docs/Web/API/IDBCursor/delete) メソッドは、返値となる [`IDBRequest`](/ja/docs/Web/API/IDBRequest) の `result` 属性の値を `undefined` にするようになりました。
- 最新の仕様書で削除されたため、`IDBDatabase.setVersion()` メソッドは削除されました。データベースのバージョンは、更新された [`IDBFactory.open()`](/ja/docs/Web/API/IDBFactory/open) メソッドで渡すことができ、`onupgradeneeded` コールバックでデータベースのスキーマの更新が可能になります。なお、バージョンの型は `DOMString` から `unsigned long long` に替わりました。また、`IDBVersionChangeRequest` インターフェイスは削除され、新たな [`IDBOpenDBRequest`](/ja/docs/Web/API/IDBOpenDBRequest) インターフェイスに置き換えられました。
- {{domxref("IDBFactory.open()")}} でデータベースを開く際に `version` 引数が指定されず、データベースが存在しない場合、バージョン `1` のデータベースが作成されるようになりました。
- [`IDBFactory.deleteDatabase()`](/ja/docs/Web/API/IDBFactory/deleteDatabase) メソッドが追加されました。
- {{domxref("IDBKeyRange")}} を介して検索するメソッド（{{domxref("IDBObjectStore.openCursor")}} や {{domxref("IDBIndex.getKey")}} など）は、単一キーまたはキー範囲を受け入れることができるようになりました。

#### その他の変更点

- SVG を含む文字列が与えられたとき、適切な MIME タイプ `image/svg+xml` が渡された場合は `DOMParser` が `SVGDocument` を生成するようになりました。
- 従来 {{ domxref("element.setAttribute()") }} が整数値の構文解析を行うときは、数値ではない文字列が含まれる場合 (例えば "42foo") にエラーを報告していました。これが仕様書へ合致させるために、数値 42 へ正しく切り詰めるようになりました。
- ESC キーで {{ domxref("Element.keydown_event", "onkeydown") }} ハンドラーが誤って呼び出されるという、間違った結果にならないようになりました。
- 従来実装されていたものの実際にはアクセスする方法がない `NameList` インターフェイスは削除されました。
- {{ domxref("document.createProcessingInstruction()") }} メソッドが HTML ドキュメントでも、XML ドキュメントの場合と同様に動作するようになりました。{{ domxref("ProcessingInstruction") }} ノードは現在も XML ドキュメントでのみサポートされていますが、ノードはドキュメントをまたいで移動させられますので、HTML ドキュメントでも同様にノードを作成することに役立ちます。
- {{ domxref("XMLHttpRequest") }} のプロパティ `responseType` の値として [Firefox 9 で導入した](/ja/docs/Mozilla/Firefox/Releases/9#dom) "`moz-json`" は、最新のドラフト仕様への更新を行い接頭辞を削除しました。[Firefox バグ 707142#c13](https://bugzil.la/707142#c13) をご覧ください。

### CSS

- CSS の三次元座標変換に対応しました。これには {{ cssxref("transform-style") }}、{{ cssxref("perspective") }}、{{ cssxref("perspective-origin") }}、{{ cssxref("backface-visibility") }} の各プロパティ、また同様に {{ cssxref("transform") }} および {{ cssxref("transform-function") }} プロパティによる三次元座標変換関数が含まれます。詳しくは [CSS の座標変換の使用](/ja/docs/Web/CSS/Guides/Transforms/Using#3d_specific_css_properties) をご覧ください。
- {{ cssxref("unicode-bidi") }} CSS プロパティへ、新たに 2 つの値 `-moz-isolation` および `-moz-plaintext` が追加されました。値 `-moz-isolation` は、要素がその環境から受けるテキストの方向の見解から切り離すことで、異なる方向のテキストであることを示すことができます。`unicode-bidi:-moz-isolation` を指定した要素は、 {{ HTMLElement("bdi") }} 要素のように動作します。値 `-moz-plaintext` は、テキストの方向の決定に CSS の {{ cssxref("direction") }} プロパティではなく Unicode のヒューリスティックな方法を用いることを示します。
- CSS の {{ cssxref("gradient/linear-gradient") }} プロパティおよび {{ cssxref("gradient/repeating-linear-gradient") }} プロパティは、新たに `to` 構文と _magic corner_ アルゴリズムをサポートするよう更新されました。これにより、グラデーションが描画されたボックスの隅へ精密に色を配置することができます。
- {{ cssxref("text-overflow") }} プロパティに処理法が一つだけ指定されている場合に、ボックスの両側へオーバーフローする場合の `text-overflow` の扱いが正しくなりました。
- ポジショニングされた {{ HTMLElement("table") }} 要素内部での {{ cssxref("position") }} プロパティの扱いが修正されました。**この変更はページのレイアウトに影響を与えますが、CSS 仕様書や他のブラウザーに従うことになりますので、レイアウトの修正は容易でしょう。**
- {{ HTMLElement("table") }} 要素のマージンの相殺が、CSS 仕様書に合致するようになりました。以前は table 要素のマージンは隣接する要素のマージンと相殺されなかったため、正しくないレイアウトになっていました。**この変更はページのレイアウトに影響を与えますが、CSS 仕様書や他のブラウザーに従うことになりますので、レイアウトの修正は容易でしょう。**

### SVG

- 最新の SVG 1.1 仕様書へ準拠するため、{{ SVGElement("mask") }} 要素は sRGB および linearRGB をサポートするように更新されました。デフォルトは sRGB です。

### ネットワーク

- HTTP ヘッダー `Accept-Charset` は、HTTP リクエスト時に送信されなくなりました。
  このヘッダーがない場合、サーバーは UTF-8 で応答する必要があります。

### 開発ツール

- {{ domxref("console") }} オブジェクトへ新たに 2 つのメソッド、{{ domxref("console/time_static", "console.time()") }} および {{ domxref("console/timeEnd_static", "console.timeEnd()") }} が追加されました。これらはページにタイマーをセットするために用いられます。
- コンテンツの背後にある HTML や CSS の調査および操作を行うすばらしい方法を提供する、[調査ツール](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/index.html) が新たに追加されました。

## Mozilla 開発者とアドオン開発者向けの変更点

アドオンを Firefox 10 へ対応させる際に発生すると思われる問題の概要に関しては、[Firefox 10 用アドオンの更新](/ja/docs/Mozilla/Firefox/Releases/10/Updating_add-ons) をご覧ください。

> [!NOTE]
> 古い [`PRBool`](https://web.archive.org/web/20210224213411/https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSPR/Reference/PRBool) データ形式は退役されました。これを参照する文書では、どこでも代わりに標準 C++ `bool` 形式を使用します。現時点では文書が更新されていませんが、将来更新されますので留意してください。

### Manifests

- インストールマニフェストに [`<em:strictCompatibility>`](https://web.archive.org/web/20210421140209/https://developer.mozilla.org/en-US/docs/Archive/Add-ons/Install_Manifests#strictcompatibility) のサポートが追加されました。これによりアドオンの作者が、拡張機能で最大バージョンのチェックを有効にすることができます。`true` に設定すると、アプリケーションのバージョンが `<em:maxVersion>` を上回っている場合にアドオンが無効になります。Firefox 10 はデフォルトで、指定された最大バージョンに関わらずアドオンは互換性があるものとします。このフラグは、その設定を上書きします。Firefox の更新により動作しなくなる可能性があることをアドオンで行っている場合はこれを設定するべきですが、アドオンにバイナリーコンポーネントが含まれている場合は常に厳密なチェックが行われますのでこれを**設定しない**ようにしてください（バイナリーコンポーネントは Firefox のメジャーリリースごとに、必ず再コンパイルが必要です）。
- 以前の動作、つまりマニフェストの `strictCompatibility` の値に関わらずすべてのアドオンで厳密な互換性チェックを行う方式に戻したい場合は、設定項目 `extensions.strictCompatibility` を `true` にしてください。

### XUL

- `chrome.manifest` ファイルを用いるブートストラップ型アドオンは、マニフェストファイルが自動的に登録されるようになりました。詳しくは [chrome.manifest によるユーザーインターフェイスの追加](https://web.archive.org/web/20210519000929/https://developer.mozilla.org/en-US/docs/Archive/Add-ons/Bootstrapped_extensions#Adding_user_interface_with_a_chrome.manifest) をご覧ください。

### XPConnect

- `Components.utils` に、デバッグ用に用意された情報へのアクセスを可能にするプロパティとメソッドがいくつか追加されました。

### インターフェイスの変更

- `mozISpellCheckingEngine` インターフェイスおよび `nsIEditorSpellCheck` インターフェイスは、再起動の不要なアドオンがスペルチェッカに辞書を追加できるように更新されました。
- `nsIBrowserHistory.lastPageVisited` 属性は削除されました。
- `nsIDocumentViewer` インターフェイスは `nsIContentViewer` に統合されました。
- `nsIURIFixup` インターフェイスに、コンバートする際にプラットフォームの文字コードではなく UTF-8 を使用することを示す `FIXUP_FLAG_USE_UTF8` フラグが追加されました。

### プラグインの変更

- 新しい変数 `NPNVdocumentOrigin` を追加しました。これは文書の生成元を返すもので、{{ domxref("window.location") }} より保護されています。

### ビルドシステムの変更

- 実際はビルドを成功できないようにしてしまう、`--disable-rdf` ビルドオプションが削除されました。RDF サポートの完全な削除を可能にする作業は進行中ですが、現在の XUL ではこの機能が必須です。RDF を必要とする最後の痕跡を削除する作業の進捗については [Firefox バグ 559505](https://bugzil.la/559505) をご覧ください。
- `--disable-smil` ビルドオプションは削除されました。
