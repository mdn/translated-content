---
title: Firefox 43 開発者向けリリースノート
short-title: Firefox 43
slug: Mozilla/Firefox/Releases/43
l10n:
  sourceCommit: 83f4e64da466670c3700110da364546253eae127
---

[Firefox Developer Edition](https://www.firefox.com/ja-JP/channel/desktop/developer/) をインストールすると、Firefox の最新の開発者向け機能を試せます。Firefox 43 は、2015 年 12 月 15 日にリリースされました。この記事では、ウェブ開発者だけでなく、Firefox および Gecko 開発者、アドオン開発者に役立つ主な変更点をまとめています。

## ウェブ開発者向けの変更点一覧

### 開発者ツール

ハイライト:

- [ウェブコンソールでサーバー側のログを記録](https://firefox-source-docs.mozilla.org/devtools-user/web_console/console_messages/index.html#server)<sup>(英語)</sup>
- [CSS の宣言を上書きしたルールをすばやく検索](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_css/index.html#overridden-declarations)<sup>(英語)</sup>
- [インスペクターのコンテキストメニュー項目 "Use in Console"](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_html/index.html#element-popup-menu)<sup>(英語)</sup>
- [ルールビューで "strict" によるフィルタリング](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_css/index.html#strict-search)<sup>(英語)</sup>
- [コンソールのネットワーク項目からネットワークモニターへのリンク](https://firefox-source-docs.mozilla.org/devtools-user/web_console/console_messages/index.html#network)<sup>(英語)</sup>
- [マークアップビューで要素に適用中の擬似クラスを示すインジケーター](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_css/index.html#setting-hover-active-focus)<sup>(英語)</sup>
- WebIDE の新しいサイドバー UI

[Firefox 42 から Firefox 43 の間に解決した開発ツール関連のバグ一覧](https://bugzilla.mozilla.org/buglist.cgi?resolution=FIXED&classification=Client%20Software&chfieldto=2015-09-19&query_format=advanced&chfield=resolution&chfieldfrom=2015-08-10&chfieldvalue=FIXED&bug_status=RESOLVED&bug_status=VERIFIED&component=Developer%20Tools&component=Developer%20Tools%3A%203D%20View&component=Developer%20Tools%3A%20Canvas%20Debugger&component=Developer%20Tools%3A%20Console&component=Developer%20Tools%3A%20Debugger&component=Developer%20Tools%3A%20Framework&component=Developer%20Tools%3A%20Graphic%20Commandline%20and%20Toolbar&component=Developer%20Tools%3A%20Inspector&component=Developer%20Tools%3A%20Memory&component=Developer%20Tools%3A%20Netmonitor&component=Developer%20Tools%3A%20Object%20Inspector&component=Developer%20Tools%3A%20Performance%20Tools%20%28Profiler%2FTimeline%29&component=Developer%20Tools%3A%20Responsive%20Mode&component=Developer%20Tools%3A%20Scratchpad&component=Developer%20Tools%3A%20Source%20Editor&component=Developer%20Tools%3A%20Storage%20Inspector&component=Developer%20Tools%3A%20Style%20Editor&component=Developer%20Tools%3A%20User%20Stories&component=Developer%20Tools%3A%20Web%20Audio%20Editor&component=Developer%20Tools%3A%20WebGL%20Shader%20Editor&component=Developer%20Tools%3A%20WebIDE&product=Firefox&list_id=12582678).

### CSS

- 接頭辞なしの標準の {{cssxref("hyphens")}} に対応しました ([Firefox バグ 953408](https://bugzil.la/953408))。
- 一括指定プロパティの {{cssxref("font")}} を {{cssxref("font-stretch")}} の値を受け入れるよう更新しました ([Firefox バグ 1057680](https://bugzil.la/1057680))。
- 最新の仕様変更に合わせ、{{cssxref(":fullscreen")}} 擬似クラスはフルスクリーン時に最上位要素だけでなく、要素の積み重ね全体を選択するようになりました ([Firefox バグ 1199522](https://bugzil.la/1199522))。
- {{cssxref("writing-mode")}} の非推奨な SVG 向け値 `lr`、`lr-tb`、`rl`、`tb`、`tb-rl` を標準プロパティのエイリアスとして CSS に追加しました ([Firefox バグ 1205787](https://bugzil.la/1205787))。

### HTML

- 複数のフレームを含む ICO 画像を指定した {{HTMLElement("img")}} 要素では、画像固有の寸法を最小フレームではなく最大フレームの寸法に設定するようになりました ([Firefox バグ 1201796](https://bugzil.la/1201796))。
- 文書のビューポートの値 (`<meta name="viewport">` で定義) を JavaScript で動的に変更できるようになりました ([Firefox バグ 976616](https://bugzil.la/976616))。

### JavaScript

#### 新しい API

- 新しい ES2016 メソッド {{jsxref("Array.prototype.includes()")}} および {{jsxref("TypedArray.prototype.includes()")}} をデフォルトで有効にしました ([Firefox バグ 1070767](https://bugzil.la/1070767))。

#### `arguments` オブジェクトの変更

- ES2015 仕様に合わせ、[アロー関数](/ja/docs/Web/JavaScript/Reference/Functions/Arrow_functions)は自身の [`arguments`](/ja/docs/Web/JavaScript/Reference/Functions/arguments) オブジェクトを持たなくなりました。`arguments` オブジェクトは外側の関数から字句的に束縛されます。ほとんどの場合、[残余引数](/ja/docs/Web/JavaScript/Reference/Functions/rest_parameters)である `(...args) => args[i]` が代替になります ([Firefox バグ 889158](https://bugzil.la/889158))。
- [残余引数](/ja/docs/Web/JavaScript/Reference/Functions/rest_parameters)と併用して [`arguments`](/ja/docs/Web/JavaScript/Reference/Functions/arguments) オブジェクトを使用できるようになりました ([Firefox バグ 1133298](https://bugzil.la/1133298))。
- 厳格モードでない関数のマッピングされた [`arguments`](/ja/docs/Web/JavaScript/Reference/Functions/arguments) オブジェクトは、関数に[残余引数](/ja/docs/Web/JavaScript/Reference/Functions/rest_parameters)、[デフォルト引数](/ja/docs/Web/JavaScript/Reference/Functions/Default_parameters)、[分割引数](/ja/docs/Web/JavaScript/Reference/Operators/Destructuring)が一切含まれない場合にのみ提供されるようになりました ([Firefox バグ 1175394](https://bugzil.la/1175394))。

#### その他の変更

- ES2016 に従い、[ジェネレーター](/ja/docs/Web/JavaScript/Reference/Statements/function*)および[ジェネレーターメソッド](/ja/docs/Web/JavaScript/Reference/Functions/Method_definitions)をコンストラクターとして使用できなくしました ([Firefox バグ 1191486](https://bugzil.la/1191486))。

### インターフェイス/API/DOM

#### DOM および HTML DOM

_変更なし。_

#### IndexedDB

- ロケールを指定してインデックスを作成できるロケール対応ソートという新機能を追加しました。これを使用して、そのロケールの規則に従ってデータをソートできます ([Firefox バグ 871846](https://bugzil.la/871846))。これは Firefox 固有の標準外機能です。

#### サービスワーカー

- 仕様に従い、{{domxref("ExtendableEvent")}} ハンドラーの外部で {{domxref("ExtendableEvent.waitUntil()")}} が呼び出された場合、Firefox は `InvalidStateError` を発生させるようになりました。さらに、{{domxref("ExtendableEvent.waitUntil", "waitUntil()")}} を複数回呼び出すと、その結果の Promise が [extend lifetime promises](https://slightlyoff.github.io/ServiceWorker/spec/service_worker/index.html#dfn-extend-lifetime-promises) のリストに積み重ねて追加されます ([Firefox バグ 1180274](https://bugzil.la/1180274))。
- {{domxref("PushMessageData")}} メソッドを実装しました ([Firefox バグ 1149195](https://bugzil.la/1149195))。

#### WebRTC

- {{domxref("HTMLCanvasElement.captureStream()")}} メソッドをデフォルトで有効にしました ([Firefox バグ 1177276](https://bugzil.la/1177276))。
- `RTCOfferOptions` の標準外の制約スタイルオプションリストを非推奨にしました。Firefox 44で完全に削除する予定です。

#### その他

- [バッテリー状態 API](/ja/docs/Web/API/Battery_Status_API)で、仕様の最近の変更で指定された {{domxref("Navigator.getBattery()")}} の新しい Promise 構文を使用するようになりました ([Firefox バグ 1050749](https://bugzil.la/1050749))。
- `User-Agent` ヘッダーを{{Glossary("Forbidden_request_header", "禁止リクエストヘッダー")}}のリストから削除したため、XHR の {{domxref("XMLHttpRequest.setRequestHeader()")}} などを介して、[Fetch](/ja/docs/Web/API/Fetch_API) の {{domxref("Headers")}} オブジェクトに設定できるようになりました ([Firefox バグ 1188932](https://bugzil.la/1188932))。
- {{domxref("MediaRecorder.MediaRecorder", "MediaRecorder()")}} コンストラクターがオプション辞書を引数として受け入れ、録音する音声/動画のカスタムビットレートを設定できるようになりました ([Firefox バグ 1161276](https://bugzil.la/1161276))。
- [パフォーマンス API](/ja/docs/Web/API/Performance_API)に属する {{domxref("PerformanceObserver")}} インターフェイスを実装しました ([Firefox バグ 1165796](https://bugzil.la/1165796))。
- Frame Timing API を追加しました。`PerformanceRenderTiming` および `PerformanceCompositeTiming` インターフェイスが使用できるようになりました ([Firefox バグ 1191178](https://bugzil.la/1191178))。
- 最新の[画面方向 API](/ja/docs/Web/API/Screen_Orientation_API)を実装しました。接頭辞なしの {{domxref("Screen.orientation")}} および {{domxref("ScreenOrientation")}} インターフェイスが使用できるようになりました ([Firefox バグ 1131470](https://bugzil.la/1131470))。標準外の `Screen.mozOrientation`、`Screen.onmozorientationchange`、`Screen.mozLockOrientation()`、`Screen.mozUnlockOrientation()` は将来削除されます。
- Linux では Windows と同様に、{{domxref("Event.timeStamp")}} が {{domxref("DOMHighResTimeStamp")}} を返すようになりました ([Firefox バグ 1026803](https://bugzil.la/1026803))。
- {{domxref("Selection")}} イベント {{domxref("Document/selectionchange_event", "selectionchange")}} および {{domxref("Node/selectstart_event", "selectstart")}}、{{domxref("Document.selectionchange_event", "Document.onselectionchange")}} および {{domxref("Node/selectstart_event", "HTMLInputElement.onselectstart")}} イベントハンドラーの実験的な対応を追加しました ([Firefox バグ 571294](https://bugzil.la/571294))。関連付けられた `Selection` オブジェクトが対象の場合、`selectionchange` イベントは {{domxref("Document")}} で発生します。または特定の {{domxref("HTMLInputElement")}} または {{domxref("HTMLTextAreaElement")}} で発生します ([Firefox バグ 1196479](https://bugzil.la/1196479))。この機能は設定項目 `dom.select_events.enabled` で制御され、Nightly を除きデフォルトで `false` です。
- Android 版 Firefox および Firefox OS で、{{domxref("MouseEvent.offsetX")}} および {{domxref("MouseEvent.offsetY")}} に対応しました ([Firefox バグ 1204841](https://bugzil.la/1204841))。
- `HTMLCanvasElement.mozFetchAsStream()` メソッドを削除しました ([Firefox バグ 1206030](https://bugzil.la/1206030))。
- ユーザー名とパスワードを含む URL を使用した場合、{{domxref("Request.Request", "Request()")}} コンストラクターおよび {{domxref("Window/fetch", "fetch()")}} が {{jsxref("TypeError")}} 例外を発生させるようになりました ([Firefox バグ 1195820](https://bugzil.la/1195820))。

### MathML

_変更なし。_

### SVG

_変更なし。_

### Audio/Video

_変更なし。_

## HTTP

_変更なし。_

## ネットワーク

_変更なし。_

## セキュリティ

- サードパーティの iframe からウェブストレージ (つまり `localStorage` および `sessionStorage`) へのアクセスは、ユーザーが[サードパーティ Cookie を無効にしている](https://support.mozilla.org/ja/kb/disable-third-party-cookies)場合に拒否されるようになりました ([Firefox バグ 536509](https://bugzil.la/536509))。
- このホワイトリストは Nightly および Aurora/Developer Edition のブラウザーでも削除しました ([Firefox バグ 1201023](https://bugzil.la/1201023))。次のバージョン (Firefox 44) では、Beta および Release 版でも削除する予定です。
- {{htmlelement("script")}} 要素と、スタイルシートにリンクする {{htmlelement("link")}} 要素にサブリソース完全性を実装しました ([Firefox バグ 992096](https://bugzil.la/992096))。

## アドオン開発者と Mozilla 開発者向けの変更点

### インターフェイス

_変更なし。_

### XUL

_変更なし。_

### JavaScript コードモジュール

_変更なし。_

### XPCOM

_変更なし。_

### プラグイン

- 将来のリリースでマルチプロセスコンテンツへ移行する準備として、[NPAPI](/ja/docs/Glossary/Plugin) プラグインをページコンテンツと同じプロセスで実行できなくしました。`dom.ipc.plugins` で始まる設定項目は使用しなくなりました。

### その他

_変更なし。_
