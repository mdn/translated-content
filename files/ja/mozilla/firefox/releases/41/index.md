---
title: Firefox 41 開発者向けリリースノート
short-title: Firefox 41
slug: Mozilla/Firefox/Releases/41
l10n:
  sourceCommit: 56f3d7018159127dbe92842413fb45d0aa7e8193
---

[Firefox Developer Edition](https://www.firefox.com/ja-JP/channel/desktop/developer/) をインストールすると、Firefox の最新の開発者向け機能を試せます。Firefox 41 は、2015 年 9 月 22 日にリリースされました。この記事では、ウェブ開発者だけでなく、Firefox および Gecko 開発者、アドオン開発者に役立つ主な変更点をまとめています。

## ウェブ開発者向けの変更点一覧

### 開発者ツール

ハイライト:

- [DOM ノードのスクリーンショットを撮影](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_html/index.html#element-popup-menu)<sup>(英語)</sup>
- [HAR としてコピー / HAR として保存](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html#copysave-all-as-har)<sup>(英語)</sup>
- [ルールビューの "Add Rule" ボタン](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_css/index.html#add-rules)<sup>(英語)</sup>
- [タブでソースを表示](https://firefox-source-docs.mozilla.org/devtools-user/view_source/index.html)<sup>(英語)</sup> (デフォルトでは無効)
- [CSS ルールをコピーするオプションを追加](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_css/index.html#copy-rules)<sup>(英語)</sup>
- [ルールビューで画像をデータ URL としてコピー](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/view_background_images/index.html)<sup>(英語)</sup>
- GCLI に CSP 情報を表示するコマンドを追加

[Firefox 40 から Firefox 41 の間に解決した開発ツール関連のバグ一覧](https://bugzilla.mozilla.org/buglist.cgi?resolution=FIXED&classification=Client%20Software&chfieldto=2015-06-29&query_format=advanced&chfield=resolution&chfieldfrom=2015-05-11&chfieldvalue=FIXED&bug_status=RESOLVED&bug_status=VERIFIED&component=Developer%20Tools&component=Developer%20Tools%3A%203D%20View&component=Developer%20Tools%3A%20Canvas%20Debugger&component=Developer%20Tools%3A%20Console&component=Developer%20Tools%3A%20Debugger&component=Developer%20Tools%3A%20Framework&component=Developer%20Tools%3A%20Graphic%20Commandline%20and%20Toolbar&component=Developer%20Tools%3A%20Inspector&component=Developer%20Tools%3A%20Memory&component=Developer%20Tools%3A%20Netmonitor&component=Developer%20Tools%3A%20Object%20Inspector&component=Developer%20Tools%3A%20Performance%20Tools%20%28Profiler%2FTimeline%29&component=Developer%20Tools%3A%20Responsive%20Mode&component=Developer%20Tools%3A%20Scratchpad&component=Developer%20Tools%3A%20Source%20Editor&component=Developer%20Tools%3A%20Storage%20Inspector&component=Developer%20Tools%3A%20Style%20Editor&component=Developer%20Tools%3A%20User%20Stories&component=Developer%20Tools%3A%20Web%20Audio%20Editor&component=Developer%20Tools%3A%20WebGL%20Shader%20Editor&component=Developer%20Tools%3A%20WebIDE&product=Firefox&list_id=12283503)。このバグの多く、特にパフォーマンスツールに関係するものは、Firefox 40 に取り込まれました。

### CSS

- 縦書き文章のレイアウト対応をデフォルトで有効にしました ([Firefox バグ 1138384](https://bugzil.la/1138384))。これにより、以下の CSS プロパティが使用できるようになります。
  - 書字方向を選択する: {{cssxref("writing-mode")}}。
  - 文字の向きを制御する: {{cssxref("text-orientation")}}。
  - 書字方向に依存しない {{cssxref("width")}} および {{cssxref("height")}} の同等のプロパティ: {{cssxref("block-size")}} および {{cssxref("inline-size")}}。
  - 書字方向に依存しない {{cssxref("min-width")}} および {{cssxref("min-height")}} の同等のプロパティ: {{cssxref("min-block-size")}} および {{cssxref("min-inline-size")}}。
  - 書字方向に依存しない {{cssxref("max-width")}} および {{cssxref("max-height")}} の同等のプロパティ: {{cssxref("max-block-size")}} および {{cssxref("max-inline-size")}}。
  - 書字方向に依存しない {{cssxref("margin-top")}}、{{cssxref("margin-right")}}、{{cssxref("margin-bottom")}}、{{cssxref("margin-left")}} の同等のプロパティ: {{cssxref("margin-block-start")}}、{{cssxref("margin-block-end")}}、{{cssxref("margin-inline-start")}}、{{cssxref("margin-inline-end")}}。
  - 書字方向に依存しない {{cssxref("padding-top")}}、{{cssxref("padding-right")}}、{{cssxref("padding-bottom")}}、{{cssxref("padding-left")}} の同等のプロパティ: {{cssxref("padding-block-start")}}、{{cssxref("padding-block-end")}}、{{cssxref("padding-inline-start")}}、{{cssxref("padding-inline-end")}}。
  - 書字方向に依存しない {{cssxref("border-top")}}、{{cssxref("border-right")}}、{{cssxref("border-bottom")}}、{{cssxref("border-left")}} と、それぞれの幅、スタイル、色の個別指定プロパティ: {{cssxref("border-block-start")}}、{{cssxref("border-block-start-width")}}、{{cssxref("border-block-start-style")}}、{{cssxref("border-block-start-color")}}、{{cssxref("border-block-end")}}、{{cssxref("border-block-end-width")}}、{{cssxref("border-block-end-style")}}、{{cssxref("border-block-end-color")}}、{{cssxref("border-inline-start")}}、{{cssxref("border-inline-start-width")}}、{{cssxref("border-inline-start-style")}}、{{cssxref("border-inline-start-color")}}、{{cssxref("border-inline-end")}}、{{cssxref("border-inline-end-width")}}、{{cssxref("border-inline-end-style")}}、{{cssxref("border-inline-end-color")}}。
  - 書字方向に依存しない {{cssxref("top")}}、{{cssxref("right")}}、{{cssxref("bottom")}}、{{cssxref("left")}} の同等のプロパティ: `offset-block-start`、`offset-block-end`、`offset-inline-start`、`offset-inline-end`。

- SVG の {{cssxref("transform-origin")}} プロパティに対応し、{{cssxref("transform-box")}} プロパティを実装しました ([Firefox バグ 923193](https://bugzil.la/923193))。

### HTML

- `href` 属性を持たない {{HTMLElement("a")}} 要素は、対話型コンテンツとして扱われなくなりました。{{HTMLElement("label")}} 要素内でクリックすると、ラベル付けされたコンテンツが有効になります ([Firefox バグ 1167816](https://bugzil.la/1167816))。
- サイトアイコン、つまりファビコンとショートカットアイコンで SVG アイコンに対応しました ([Firefox バグ 366324](https://bugzil.la/366324))。
- [`<link rel="preconnect">`](/ja/docs/Web/HTML/Reference/Elements/link)で [`crossorigin`](/ja/docs/Web/HTML/Reference/Elements/link#crossorigin) 属性に対応しました ([Firefox バグ 1174152](https://bugzil.la/1174152))。
- picture 要素がリサイズやビューポートの変更に反応しない問題を修正しました ([Firefox バグ 1135812](https://bugzil.la/1135812))。

### JavaScript

- `Date.prototype` が {{jsxref("Date")}} インスタンスではなく、通常のオブジェクトになりました ([Firefox バグ 861219](https://bugzil.la/861219))。
- {{jsxref("Date.prototype.toString")}} がジェネリックメソッドになりました ([Firefox バグ 861219](https://bugzil.la/861219))。
- {{jsxref("Symbol.species")}} を追加しました ([Firefox バグ 1131043](https://bugzil.la/1131043))。
- [`Map[Symbol.species]`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Map/Symbol.species) および [`Set[Symbol.species]`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Set/Symbol.species) ゲッターを追加しました ([Firefox バグ 1131043](https://bugzil.la/1131043))。
- 標準外の [let 式](/ja/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features#statements_2)への対応を廃止しました ([Firefox バグ 1023609](https://bugzil.la/1023609))。
- {{jsxref("Functions/Default_parameters", "デフォルト値の代入を伴う構造分解引数", "#既定値のある構造分解の引数", 1)}}に対応しました ([Firefox バグ 1018628](https://bugzil.la/1018628))。
- ES2015 に従い、[メソッド定義](/ja/docs/Web/JavaScript/Reference/Functions/Method_definitions)で波括弧が必要になりました。波括弧がない構文はエラーになります ([Firefox バグ 1150855](https://bugzil.la/1150855))。
- ジェネレーターメソッドを除く、[メソッド定義](/ja/docs/Web/JavaScript/Reference/Functions/Method_definitions)をコンストラクターとして使用できなくなりました ([Firefox バグ 1059908](https://bugzil.la/1059908)、[Firefox バグ 1166950](https://bugzil.la/1166950))。
- ES2015 仕様への準拠の一環として、`([a, b]) = [1, 2]` や `({a, b}) = { a: 1, b: 2 }` のような、括弧で囲まれた[分割代入](/ja/docs/Web/JavaScript/Reference/Operators/Destructuring)パターンを無効とし、{{jsxref("SyntaxError")}} を発生させるようになりました。詳細は [Jeff Walden のブログ記事](https://whereswalden.com/2015/06/20/new-changes-to-make-spidermonkeys-and-firefoxs-parsing-of-destructuring-patterns-more-spec-compliant/)を参照してください。
- [`new.target`](/ja/docs/Web/JavaScript/Reference/Operators/new.target) 構文を追加しました ([Firefox バグ 1141865](https://bugzil.la/1141865))。

### インターフェイス/API/DOM

#### HTML 編集 API

- 切り取り、コピー、貼り付けのコマンド処理を改良し、ウェブコンテンツを JavaScript からプログラム的にコピーおよび切り取りできるようにしました。
  - 引数に `'paste'` コマンドを指定した {{domxref("Document.queryCommandSupported()")}} は、操作を実行する十分な権限がない場合に `false` を返します ([Firefox バグ 1161721](https://bugzil.la/1161721))。
  - 引数に `'cut'` または `'copy'` コマンドを指定した {{domxref("Document.queryCommandSupported()")}} は、ユーザー操作または特権コードのコンテキストで呼び出された場合に `true` を返します ([Firefox バグ 1162952](https://bugzil.la/1162952))。
  - 引数に `'cut'` または `'copy'` コマンドを指定した {{domxref("Document.execCommand()")}} は、ユーザー操作または特権コードのコンテキストで呼び出された場合にのみ動作します ([Firefox バグ 1012662](https://bugzil.la/1012662))。
  - コマンドがサポートされていないか有効でない場合、{{domxref("Document.execCommand()")}} は例外を発生させません ([Firefox バグ 1027560](https://bugzil.la/1027560))。

#### イベント

- 標準外の {{domxref("CloseEvent")}} イベントの `initCloseEvent()` メソッド、および {{domxref("Document/createEvent", "document.createEvent('CloseEvent')")}} メソッドを使用した {{domxref("CloseEvent")}} の生成機能を削除しました。代わりに標準コンストラクターである {{domxref("CloseEvent.CloseEvent", "CloseEvent()")}} を使用してください ([Firefox バグ 1161950](https://bugzil.la/1161950))。
- デスクトップ版では、Nightly で {{domxref("PointerEvent")}} がデフォルトで有効になりました。Developer Edition、Beta、Release では有効にならず、少なくとも一部のバージョンでは有効になる予定はありません ([Firefox バグ 1166347](https://bugzil.la/1166347))。
- 接頭辞なしの {{domxref("MouseEvent.movementX")}} および {{domxref("MouseEvent.movementY")}} を追加しました。接頭辞付きのプロパティは非推奨になり、将来のある時点で削除される予定です ([Firefox バグ 1164981](https://bugzil.la/1164981))。

#### ウェブ暗号

- {{domxref("SubtleCrypto.importKey()")}} および {{domxref("SubtleCrypto.exportKey()")}} が `ECDH` 鍵に対応しました ([Firefox バグ 1050175](https://bugzil.la/1050175))。

#### Canvas API

- {{domxref("HTMLCanvasElement.captureStream()")}} と `CanvasCaptureMediaStream` を追加し、リアルタイムで {{HTMLElement("canvas")}} の表示内容をストリームできるようにしました ([Firefox バグ 1032848](https://bugzil.la/1032848))。
- {{domxref("MediaStream.id")}} がストリーム固有の ID を返すようになりました ([Firefox バグ 1089798](https://bugzil.la/1089798))。
- {{domxref("CanvasRenderingContext2D.filter")}} の初期値が正しく `none` に設定されるようになりました ([Firefox バグ 1163124](https://bugzil.la/1163124))。

#### サービスワーカー

- 実験的な[サービスワーカー](/ja/docs/Web/API/Service_Worker_API)の実装を改善しました。
  - {{domxref("ServiceWorkerGlobalScope.skipWaiting()")}} を実装しました ([Firefox バグ 1131352](https://bugzil.la/1131352))。
  - {{domxref("Clients.claim()")}} を追加しました ([Firefox バグ 1130684](https://bugzil.la/1130684))。
  - サービスワーカーのその他の機能イベントが {{domxref("ExtendableEvent")}} を継承し、{{domxref("ExtendableEvent.waitUntil", "waitUntil()")}} メソッドを使用できるようになりました ([Firefox バグ 1160527](https://bugzil.la/1160527))。

- {{domxref("CacheStorage")}} および {{domxref("Cache")}} インターフェイスに対応しました ([Firefox バグ 1110144](https://bugzil.la/1110144))。

#### WebGL

- `failIfMajorPerformanceCaveat` WebGL コンテキスト属性を追加しました。システムの性能が低い場合にコンテキストの生成を失敗させる必要があるかを示すため、{{domxref("HTMLCanvasElement.getContext()")}} で WebGL コンテキストを生成するときに設定できます ([Firefox バグ 1164970](https://bugzil.la/1164970))。

#### WebRTC

- {{domxref("RTCPeerConnection")}} を構築するときに STUN サーバーを指定しなかった場合、Firefox はデフォルトの STUN サーバーを提供しなくなりました。WebRTC 接続を確立するには、サーバーを指定する必要があります。

#### その他

- OS X および Windows で、{{domxref("Navigator.onLine")}} がネットワーク接続状態に応じて変化するようになりました (以前は「オフライン作業」モードを選択していない限り常に `true` を返していました) ([Firefox バグ 654579](https://bugzil.la/654579))。
- [ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)で {{domxref("MessagePort")}} および {{domxref("MessageChannel")}} を使用できるようになり、すべてのコンテキストでデフォルトで有効になりました ([Firefox バグ 952139](https://bugzil.la/952139)、[Firefox バグ 911972](https://bugzil.la/911972))。
- [ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)で User Timing API を使用できるようになりました ([Firefox バグ 1155761](https://bugzil.la/1155761))。
- [ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)で[通知 API](/ja/docs/Web/API/Notifications_API)を使用できるようになりました ([Firefox バグ 916893](https://bugzil.la/916893))。
- [ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)で `DOMRequest` および `DOMCursor` を使用できるようになりました ([Firefox バグ 1167650](https://bugzil.la/1167650))。
- [CSS フォント読み込み API](/ja/docs/Web/API/CSS_Font_Loading_API)を完全に実装し、デフォルトで有効にしました ([Firefox バグ 1149381](https://bugzil.la/1149381))。
- プライベート文書 (プライベートウィンドウで閲覧している文書) と非プライベート文書の間で Shared Worker を共有できなくなりました ([Firefox バグ 1177621](https://bugzil.la/1177621))。
- {{domxref("URL.searchParams")}} プロパティを読み取り専用にしました ([Firefox バグ 1174731](https://bugzil.la/1174731))。
- {{domxref("HTMLAnchorElement.hash")}} プロパティが URL フラグメントをデコードしないようになりました ([Firefox バグ 1093611](https://bugzil.la/1093611))。

### MathML

#### 新しいデフォルトフォントと代替フォントの処理

数式には特殊なフォントが必要です。これまで、これらのフォントは `mathml.css` ユーザーエージェントスタイルシート ({{MathMLElement("math")}} タグに `font-family` を設定) と設定項目 `font.mathfont-family` (伸縮する大型演算子で使用する代替フォントを設定) にハードコードされていました。Firefox 41 では、`<math>` タグに自動的に設定される内部言語 `x-math` と、対応する設定項目 (例: `font.name.serif.x-math`) を導入しました。ユーザーエージェントスタイルシートは `<math>` タグの `font-family` を serif に設定し、設定項目 `font.mathfont-family` を `font.name.serif.x-math` に置き換えました。すべてのプラットフォームで、代替フォントには基本的に "Latin Modern Math" を先頭にした同じリストを使用します。デフォルトフォントと代替フォントは、標準の言語別フォント設定メニューから設定できます。詳細は [Firefox バグ 947654](https://bugzil.la/947654)、[Firefox バグ 1160456](https://bugzil.la/1160456)を参照してください。

### SVG

- サイトアイコン (ファビコン、ショートカットアイコン) が SVG に対応しました ([Firefox バグ 366324](https://bugzil.la/366324))。

### Audio/Video

- 設定項目 `media.autoplay.enabled` が、信頼されていない {{domxref("HTMLMediaElement.play()")}} の呼び出し、つまりユーザー操作ではないスクリプトからの呼び出しにも適用されるようになりました ([Firefox バグ 659285](https://bugzil.la/659285))。

## ネットワーク

- `X-Content-Duration` ヘッダーに対応しなくなりました ([Firefox バグ 1160695](https://bugzil.la/1160695))。
- HTTP/2 プロトコルのドラフト版に対応しなくなりました ([Firefox バグ 1132357](https://bugzil.la/1132357))。

## セキュリティ

- [CSP](/ja/docs/Web/HTTP/Guides/CSP) 1.1 の `manifest-src` [ディレクティブ](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)に対応しました ([Firefox バグ 1089255](https://bugzil.la/1089255))。
- Firefox の以前のバージョンでは、[コンテンツセキュリティポリシー](/ja/docs/Web/HTTP/Guides/CSP)の referrer ディレクティブの値 `origin-when-cross-origin` を `origin-when-crossorigin` と誤って記述していました。これは不足していたハイフンを追加する形で修正されました。

## アドオン開発者と Mozilla 開発者向けの変更点

### XUL

_変更なし。_

### JavaScript コードモジュール

_変更なし。_

### XPCOM

_変更なし。_

### インターフェイス

_変更なし。_

### その他

- ウィンドウのルートウィジェットを {{HTMLElement("canvas")}} に描画するための、chrome コンテキスト限定の新しい内部 API を追加しました: `CanvasRenderingContext2D.drawWidgetAsOnScreen()`。この API はオペレーティングシステムを使用して画面上のウィジェットのスナップショットを取得します。詳細は [Firefox バグ 1167477](https://bugzil.la/1167477)を参照してください。
