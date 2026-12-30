---
title: Firefox 22 開発者向けリリースノート
short-title: Firefox 22
slug: Mozilla/Firefox/Releases/22
l10n:
  sourceCommit: b25798255cfb773885c94557b74179400ac7153d
---

Firefox 22 は米国時間 2013 年 6 月 25 日にリリースされました。この記事では、ウェブ開発者だけでなく、Firefox および Gecko の開発者、アドオン開発者にも有益な主な変更点を掲載しています。

## ウェブ開発者向けの変更点一覧

### HTML

- HTML5 の {{HTMLElement("data")}} 要素を実装しました ([Firefox バグ 839371](https://bugzil.la/839371))。
- HTML5 の {{HTMLElement("time")}} 要素を実装しました ([Firefox バグ 629801](https://bugzil.la/629801))。
- {{HTMLElement("input")}} 要素の `range` 状態 (`<input type="range">`) を実装しました。この状態は `dom.experimental_forms_range` 設定で制御され、現在は Nightly および Aurora チャンネルでのみデフォルトで有効です ([Firefox バグ 841948](https://bugzil.la/841948))。
- ウェブコンポーネント仕様の一部である {{HTMLElement("template")}} 要素に対応しました ([Firefox バグ 818976](https://bugzil.la/818976))。

### JavaScript

- [Asm.js](ja.wikipedia.org/wiki/Asm.js) の最適化が有効になり、パフォーマンス向上のために C/C++ アプリケーションを JavaScript のサブセットにコンパイルできるようになりました。
- ES2015 の[アロー関数](/ja/docs/Web/JavaScript/Reference/Functions/Arrow_functions)構文を実装しました ([Firefox バグ 846406](https://bugzil.la/846406))。
- 新しい [Object.is](/ja/docs/Web/JavaScript/Reference/Global_Objects/Object/is) 関数が追加されました ([Firefox バグ 839979](https://bugzil.la/839979))。
- ジェネレーター式内の [`arguments`](/ja/docs/Web/JavaScript/Reference/Functions/arguments) は、外側のレキシカルスコープから継承されるようになりました ([Firefox バグ 848051](https://bugzil.la/848051))。
- ES2015 の Proxy の {{jsxref("Global_Objects/Proxy/Proxy/preventExtensions", "preventExtensions")}} トラップを実装しました ([Firefox バグ 789897](https://bugzil.la/789897))。

### DOM

- `XMLHttpRequest` の `multipart` プロパティと `multipart/x-mixed-replace` レスポンスへの対応を終了しました。これは Gecko だけの機能であり、標準化されませんでした。代わりに、[Server-Sent Events](/ja/docs/Web/API/Server-sent_events)、[WebSocket API](/ja/docs/Web/API/WebSockets_API)、または progress イベントのたびに `responseText` を調べる方法を使用できます。
- [ウェブ通知](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API) に対応しました ([Firefox バグ 782211](https://bugzil.la/782211))。
- {{domxref("FormData")}} の `append()` メソッドが、省略可能な第三引数 `filename` を受け取るようになりました ([Firefox バグ 690659](https://bugzil.la/690659))。
- `Node.isSupported` を削除しました ([Firefox バグ 801562](https://bugzil.la/801562))。
- `Node.setUserData()` および `Node.getUserData()` をウェブコンテンツ向けには削除し、クロームコンテンツ向けには非推奨としました ([Firefox バグ 842372](https://bugzil.la/842372))。
- 仕様書で求められたため、{{domxref("Element.attributes")}} プロパティを {{domxref("Node")}} から移転しました ([Firefox バグ 844134](https://bugzil.la/844134))。
- **Ambient Light Events** の Mac OS X バックエンドを実装しました。
- HTML 名前空間でローカル名が `<bgsound>`、`<multicol>`、`<image>` である要素は、{{domxref("HTMLSpanElement")}} インターフェイスを実装しなくなりました。`<bgsound>` は {{domxref("HTMLUnknownElement")}} を、`<image>` は {{domxref("HTMLElement")}} を実装します。
- {{ domxref("NodeIterator.detach") }} は何も行わないようになりました ([Firefox バグ 823549](https://bugzil.la/823549))。
- {{domxref("BlobEvent")}} インターフェイスを実装しました ([Firefox バグ 834165](https://bugzil.la/834165))。
- 仕様に合わせ、`HTMLMediaElement.crossorigin` および `HTMLInputElement.inputmode` プロパティを削除しました。対応する仕様上の名前は、それぞれ {{domxref("HTMLMediaElement.crossOrigin")}} と `HTMLInputElement.inputMode` です ([Firefox バグ 847370](https://bugzil.la/847370) および [Firefox バグ 850346](https://bugzil.la/850346))。
- WebRTC: Media Stream API および Peer Connection API にデフォルトで対応しました。
- ウェブコンポーネント: `Document.register()` メソッドを実装しました ([Firefox バグ 783129](https://bugzil.la/783129))。
- `ProgressEvent.initProgressEvent()` コンストラクターメソッドを削除しました。標準のコンストラクターである {{domxref("ProgressEvent.ProgressEvent", "ProgressEvent()")}} を使って {{domxref("ProgressEvent")}} を構築、初期化してください ([Firefox バグ 843489](https://bugzil.la/843489))。
- {{domxref("Element/cut_event", "cut")}}、{{domxref("Element/copy_event", "copy")}}、{{domxref("Element/paste_event", "paste")}} の各イベントに関連付けられた操作データに、{{domxref("ClipboardEvent.clipboardData")}} プロパティからアクセスできるようになりました ([Firefox バグ 407983](https://bugzil.la/407983))。
- {{domxref("HTMLTimeElement")}} インターフェイスを実装しました ([Firefox バグ 629801](https://bugzil.la/629801))。
- {{domxref("Worker")}} コンストラクターに不正な URL を渡すと、`SECURITY_ERR` 型の {{domxref("DOMException")}} が発生するようになりました ([Firefox バグ 587251](https://bugzil.la/587251))。

### CSS

- [CSS フレックスボックスレイアウト](/ja/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts) をデフォルトで有効にしました ([Firefox バグ 841876](https://bugzil.la/841876))。
- 仕様書の変更に従って、{{cssxref("min-width")}} および {{cssxref("min-height")}} の初期値をフレックスボックスアイテムでも `0` に戻しました ([Firefox バグ 848539](https://bugzil.la/848539))。
- CSS 条件文 ({{cssxref("@supports")}} および {{domxref("CSS.supports_static", "CSS.supports()")}}) をデフォルトで有効にしました ([Firefox バグ 855455](https://bugzil.la/855455))。
- {{cssxref("background-clip")}} および {{cssxref("background-origin")}} プロパティを、一括指定の {{cssxref("background")}} プロパティで利用できるようにしました ([Firefox バグ 570896](https://bugzil.la/570896))。

## アドオン開発者と Mozilla 開発者向けの変更点

- `nsITreeView` のメソッド `nsITreeView.getCellProperties`、`nsITreeView.getColumnProperties` および `nsITreeView.getRowProperties` から、引数 `properties` を削除しました。これらのメソッドは空白で区切られたプロパティ名の文字列を返すようになります。([Firefox バグ 407956](https://bugzil.la/407956))
- `inIDOMUtils.getCSSPropertyNames` メソッドを実装しました。これはサポートしているすべての [CSS プロパティ](/ja/docs/Web/CSS/Reference)名を返します。
- さらなる変更点については [こちら](https://blog.mozilla.org/addons/2013/06/03/compatibility-for-firefox-22/) ([日本語訳](https://dev.mozilla.jp/2013/06/firefox-22-addon-compatibility/)) をご覧ください。

### Firefox 開発者ツール

- [フォントインスペクター](https://hacks.mozilla.org/2013/04/developer-tools-update-firefox-22/)が、コンピューター内のどのフォントがページに適用されているかを表示します。
- ハイライト表示によるフィードバックで、ページのどの領域がいつ再描画されたかを示します。
- 開発ツールをブラウザーの下側だけでなく、右側にもドッキング可能になりました。
- 開発ツール内の一部ペインを [XUL から HTML](https://bugzil.la/875727) に切り替えました。例えば CSS ルールビューアーは、`cssruleview.xul` ではなく chrome://browser/content/devtools/cssruleview\.xhtml になりました。これらのペインを拡張するには、ペインに直接オーバーレイを追加するのではなく、外側の XUL 文書にオーバーレイとスクリプトを追加して、読み込みイベントリスナーを設定し、HTML 文書を変更できます。
- デバッガで、スタックトレースが上側にパンくずリストのように表示されるようになりました。またスクリプト一覧がパネルの左側に表示されるようになりました。

## 関連情報

- [Firefox 22 ベータ版リリースノート](https://website-archive.mozilla.org/www.mozilla.org/firefox_releasenotes/en-us/firefox/22.0beta/releasenotes/)
- [Firefox 22 アドオン互換性情報](https://blog.mozilla.org/addons/2013/06/03/compatibility-for-firefox-22/)
