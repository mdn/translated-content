---
title: Firefox 12 開発者向けリリースノート
short-title: Firefox 12
slug: Mozilla/Firefox/Releases/12
l10n:
  sourceCommit: 83f4e64da466670c3700110da364546253eae127
---

Firefox 12 は、米国時間 2012 年 4 月 24 日にリリースされました。この記事では、開発者に影響する Firefox 12 の変更点をまとめています。また、このリリースの新機能や主なバグ修正について説明し、ウェブ開発者とアドオン開発者向けの詳しいドキュメントへのリンクを掲載しています。

## ウェブ開発者向けの変更点一覧

### HTML

- `title` 属性に改行文字を含められるようになり、複数行のツールチップを表示できるようになりました。
- JavaScript が無効である場合、[仕様](https://html.spec.whatwg.org/multipage/canvas.html)に従った代替コンテンツではなく {{HTMLElement("canvas")}} 要素が表示されていましたが、代替コンテンツが表示されるようになりました。
- {{HTMLElement("video")}} 要素の `crossorigin` 属性に対応しました。

### CSS

- {{cssxref("text-align-last")}} プロパティに対応しました（接頭辞付き）。

### JavaScript

- シャープ変数（Netscape 由来の標準外拡張仕様）への対応が打ち切られました。
- {{jsxref("ArrayBuffer.prototype.slice()")}} が実装されました。

### DOM

- {{domxref("DOMParser")}} が HTML 文書フラグメントの構文解析に対応しました。
- {{domxref("XMLHttpRequest")}} の `timeout` プロパティと "timeout" イベント、および {{domxref("XMLHttpRequestEventTarget")}} インターフェイス上の `ontimeout` イベントハンドラーを使ったタイムアウトに対応しました。
- {{domxref("XMLHttpRequest")}} が [`data:` URL](/ja/docs/Web/URI/Reference/Schemes/data) から読み込めるようになりました。
- {{domxref("XMLHttpRequest")}} で大量のデータをダウンロードするとき、`responseType` に "moz-blob" を設定すると、受信済みのデータをすべて含む {{domxref("Blob")}} が `response` として渡される `progress` イベントハンドラーが定期的に呼び出されるようになりました。これにより、すべてのデータの到着を待たずに、ハンドラー内でデータの処理を開始できます。
- Gecko が Android 上で [マルチタッチ](/ja/docs/Web/API/Touch_events) に対応しました。従来は一度に 1 つのタッチしか認識できませんでした。
- エディター（フォーム）上で IME を使った文字入力を行っている場合、従来は確定後に `input` イベントが発生していましたが、Firefox 12 では、IME で編集中の文字列が変更されたことを示す `compositionupdate` イベントの直後にも `input` イベントが発生するようになりました。これにより、`input` イベントハンドラーを使って、日本語入力中にも未確定文字列を含めたフォームの入力内容を取得することが可能となりました。
- DOM 4 仕様で定義されている {{domxref("DOMError")}} が実装されました。
- {{domxref("Document.createNodeIterator()")}} メソッドが DOM 4 仕様に適合するように更新されました。これにより、`whatToShow` および `filter` 引数がオプションになり、標準外の第四引数である `entityReferenceExpansion` が削除されます。
- {{domxref("Blob")}} インターフェイスの `slice()` メソッドは符号付き 64 ビット整数の範囲外の `start` の値と `end` の値を正しく受け取れないバグによる影響を受けていましたが、この問題は修正されました。
- {{domxref("element.getBoundingClientRect()")}} メソッドが要素の矩形の境界を算出するときに [CSS の変形](/ja/docs/Web/CSS/Guides/Transforms/Using) の効果を考慮するようになりました。
- {{domxref("HTMLMediaElement")}} の `crossOrigin` プロパティに対応しました。

#### 新しい Web API

- Network Information API: {{domxref("Navigator.connection", "window.navigator.connection")}} に実験的に対応しました（接頭辞付き）。
- WebTelephony API: `window.navigator.mozTelephony` が実装され、端末上での電話の発信、応答、管理に対応しました。
- WebSMS API: モバイル端末で SMS テキストメッセージを送信するための `window.navigator.mozSms` が利用可能になりました。
- 画面輝度 API: `window.screen.mozEnabled` と `window.screen.mozBrightness` が追加され、端末の画面の輝度を制御できるようになりました。

### SVG

- `SVGTests` DOM API に対応しました。([Firefox バグ 607854](https://bugzil.la/607854))
- {{ domxref("SVGStringList") }} DOM インターフェイスが標準外の `length` プロパティに対応しました（[Firefox バグ 711958](https://bugzil.la/711958)）。

### MathML

- MathML 式の方向性を制御する `dir` 属性に対応しました。{{MathMLElement("math")}}、{{MathMLElement("mrow")}}、{{MathMLElement("mstyle")}} の各要素と、[MathML トークン要素](/ja/docs/Web/MathML/Reference/Element#トークン要素)で使用できます。これは特に一部の [アラビア語数学的表記](https://www.w3.org/TR/arabic-math/) で必要とされるものです。
- MathML3 で定義された配置属性 `align` に対応しました。{{MathMLElement("munder")}}、{{MathMLElement("mover")}}、{{MathMLElement("munderover")}} の各要素で使用できます。

### ネットワーク

- 以前は、WebSocket チャンネルが予期しないエラー、または仕様で規定されていないエラー状況によってクローズしたとき、Gecko は `CLOSE_NORMAL` クローズコードを報告していました。現在は代わりに `CLOSE_GOING_AWAY` を報告します。

### 開発者ツール

- [ウェブコンソール](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html)は、コンソールが開いていないときにエラーメッセージと {{domxref("console/log_static", "console.log()")}} で追加されたログエントリーをキャッシュし、コンソールを開いたときに表示するようになりました。
- [三次元ビュー](https://firefox-source-docs.mozilla.org/devtools-user/3d_view/index.html) で "r" キーを押すことにより、ズームレベル、移動、回転をリセットできるようになりました。
- [三次元ビュー](https://firefox-source-docs.mozilla.org/devtools-user/3d_view/index.html) でノードを選択した後に "x" キーを押すことにより、そのノードを隠すことができるようになりました。
- [ソースエディター](https://firefox-source-docs.mozilla.org/devtools-user/keyboard_shortcuts/index.html#source-editor) にいくつかの新しい編集機能とキーボードショートカットが追加されました。詳細は、[ソースエディターの利用](https://firefox-source-docs.mozilla.org/devtools-user/keyboard_shortcuts/index.html#source-editor)を参照してください。

Mozilla は人気のアドオン [Firebug](https://getfirebug.com/) を補完する独自のウェブ開発者ツールの統合作業を進めています。これらのツールの詳細と、Firefox 外部のウェブ開発関連リソースの一覧は、[ウェブ開発者ツール](https://firefox-source-docs.mozilla.org/devtools-user/index.html)<sup>(英語)</sup> を参照してください。

### その他の変更点

- GEOSTD8 文字セットは、これまでも完全には対応していませんでしたが、現在はまったく対応していません。

## Mozilla 開発者とアドオン開発者向けの変更点

### JavaScript コードモジュール

#### source-editor.jsm

- `resetUndo()` メソッドが追加され、undo スタックをクリアできるようになりました。
- ソースエディターに検索機能を提供するメソッドとして、`find()`、`findNext()`、`findPrevious()` が追加されました。

### XUL

- `chromemargin` 属性の値の定義が若干変更されました。これにより、デフォルトのウィンドウ枠幅が異なる各プラットフォームで、クロスプラットフォームな XUL コードの見た目を簡単に揃えられるようになりました。

### XPCOM

- `nsISupports` プロキシーが削除されました。代わりに runnable を使ってください。
- Firefox 11 では、オブジェクト参照が `null` のときに `Components.utils.getWeakReference()` が例外を発生させるように変更されていましたが、以前のように何も通知せず失敗する動作に戻りました。

### XPConnect

- XPConnect で使用した場合に `PRUint64` データ型が誤って `PRint64` と実質的に同じになっていた問題が修正されました。

### インターフェイスの変更

- `nsIScreen_MOZILLA_2_0_BRANCH` インターフェイスが `nsIScreen` へ統合されました。このインターフェイスで定義されていた API（画面の最低輝度の調節）はこれまで文書化されていませんでしたが、これを機に文書化されました。
- `nsIScriptError2` インターフェイスが `nsIScriptError` に統合されました。
- `nsIDownloadManager.addDownload()` は同期ではなく非同期で処理されるようになりました。
- `imgIContainerObserver.frameChanged()` メソッドの第一引数として、対応するリクエストを識別する `imgIRequest` オブジェクトが渡されるようになりました。
- タッチイベントを合成できるように、`nsIDOMWindowUtils.sendTouchEvent()` メソッドが追加されました。
- `nsISelectionController.scrollSelectionIntoView` の呼び出し時にスクロール定数として `SCROLL_CENTER_VERTICALLY` を指定すると、指定したコンテンツを表示領域の垂直方向中央までスクロールできるようになりました。
- `nsIMemoryMultiReporter.explicitNonHeap` 属性が追加されました。この属性を使うと、パスが "explicit" で始まり、かつ種別が `KIND_NONHEAP` であるすべての測定値の合計を、より効率的に取得できます。
- `nsIDOMWindowUtils.paintingSuppressed` 属性が追加されました。この論理値は、ウィンドウで現在描画が抑制されているかどうかを示します。これはモバイル端末で、十分なコンテンツが読み込まれる前にページを描画しようとして、表示が弾むようになるのを防ぐために使われます。
- `nsIDocCharset` と `nsIDocumentCharsetInfo` の各インターフェイスが `nsIDocShell` に統合されました。この作業の一環として、以前の `forcedDetector` 属性も削除されました。この属性は機能していませんでした。

### SpiderMonkey

- `JSThread` が削除されました。
- `JSThreadData` が `JSRuntime` に統合されました。

### ビルド

- Windows でビルドする場合は、Windows 7 SDK をインストールする必要があります。

### その他の変更点

- Midas として知られるエディターコンポーネントは、特権コードからのイベントのみを受け付けるようになりました。
