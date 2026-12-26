---
title: Firefox 162 release notes for developers (Stable)
short-title: Firefox 162 (Stable)
slug: Mozilla/Firefox/Releases/162
l10n:
  sourceCommit: 000e3f6aa11f72ea607253dea25e4e7f41fed6b3
---

このページでは、開発者に影響する Firefox 162 の変更点をまとめています。
Firefox 162 は、米国時間 [2026 年 12 月 8 日](https://whattrainisitnow.com/release/?version=162) にリリースされました。

## ウェブ開発者向けの変更点一覧

### アクセシビリティ

- [`sectionheader`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role) および [`sectionfooter`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role) ARIA ロールをサポートしました。これらはセクションのヘッダーとフッターを識別するもので、ページレベルのランドマークロールである [`banner`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) や [`contentinfo`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role) とは異なります。`<article>`、`<aside>`、`<main>`、`<nav>`、`<section>` 要素の内部にある {{HTMLElement("header")}} または {{HTMLElement("footer")}} 要素は、`generic` の代わりに `sectionheader` または `sectionfooter` ロールを持つようになります ([Firefox bug 1893684](https://bugzil.la/1893684))。

### HTML

- [`headingoffset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingoffset) および [`headingreset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingreset) グローバル属性と、これらに対応する {{domxref("HTMLElement.headingOffset")}} および {{domxref("HTMLElement.headingReset")}} プロパティをサポートしました。`headingoffset` 属性は、要素内にある見出しの計算済み見出しレベルを引き上げます。たとえば、再使用可能なカードのタイトルとして `<h1>` を使用している場合に `<section headingoffset="1">` の内部にカードを置くと、カードのマークアップを変更することなくタイトルがレベル 2 の見出しになります。`headingreset` 属性は、設定した要素の内部にある見出しに祖先要素のオフセットが適用されることを抑止します ([Firefox bug 2044348](https://bugzil.la/2044348))。
- {{HTMLElement("link",,"blocking")}}、{{HTMLElement("script",,"blocking")}}、{{HTMLElement("style",,"blocking")}} 要素の `blocking="render"` 属性をサポートしました。
  これにより指定したスタイルシートの読み込みやスクリプトの実行が完了するまで {{Glossary("Render blocking", "レンダーブロッキング")}} することができるため、ページが初めにスタイル未適用や不完全な状態で表示されることがなくなります。
  また、`blocking="render"` と [`<link rel="expect">`](/ja/docs/Web/HTML/Reference/Attributes/rel#expect) を組み合わせることで、文書内の特定の要素が解析されるまでレンダリングをブロックできます ([Firefox bug 2088945](https://bugzil.la/2088945))。
- 文書に複数の [`<script type="importmap">`](/ja/docs/Web/HTML/Reference/Elements/script/type/importmap) 要素を含められるようになりました。Firefox はインポートマップを登録するときに、[複数のインポートマップを 1 つのマップに統合](/ja/docs/Web/HTML/Reference/Elements/script/type/importmap#複数のインポートマップの統合) します。これにより、すべてのモジュールマッピングを事前に 1 つのインポートマップで宣言する必要がなくなりました ([Firefox bug 2093267](https://bugzil.la/2093267))。

### CSS

- [CSS 型付きオブジェクトモデル (CSS Typed OM)](/ja/docs/Web/API/CSS_Typed_OM_API) API を、すべてのチャネルでデフォルトで有効にしました。これは CSS プロパティの値を型付き JavaScript オブジェクトとして公開することで、{{domxref("HTMLElement.attributeStyleMap")}} や {{domxref("Element.computedStyleMap()")}} を通してアクセス可能にするとともに、`CSS.px()` や `CSS.em()` などの [CSS 数値ファクトリー関数](/ja/docs/Web/API/CSS/factory_functions_static) を提供します ([Firefox bug 2089681](https://bugzil.la/2089681))。
- {{cssxref("background-clip")}} プロパティの `border-area` 値をサポートしました。これは要素の境界線の内側の領域で背景を切り取るもので、透明な境界線の領域も含まれます ([Firefox bug 2093287](https://bugzil.la/2093287))。
- {{cssxref(":heading")}} および {{cssxref(":heading_function", ":heading()")}} 擬似クラスをサポートしました。`:heading` はすべての見出し要素 (`<h1>` から `<h6>`) に一致します。また、`:heading()` は `:heading(2, 3)` のように、カンマ区切りの整数リストのレベルに含まれる見出し要素に一致します。`:heading()` は計算済み見出しレベルを使用するため、[`headingoffset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingoffset) および [`headingreset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingreset) 属性を考慮します ([Firefox bug 2044348](https://bugzil.la/2044348))。

### JavaScript

- [`\A`、`\z`、`\Z` のバッファー境界アサーション](/ja/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) を、`u` または `v` フラグを指定した正規表現でサポートしました。[`m`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/multiline) フラグによって `^` や `$` が 行の境界に一致する場合でも、`\A` は文字列全体の先頭に一致、また `\z` は文字列全体の終端に一致します。`\Z` は `\z` と同様に文字列の終端に一致しますが、文字列の終端にある改行の前でも一致します ([Firefox bug 2059792](https://bugzil.la/2059792))。

### HTTP

- リクエストのボディのストリーミングが可能になりました。これによりウェブアプリケーションは {{domxref("ReadableStream")}} を使用して、(はじめにボディ全体をバッファリングすることなく) データを段階的に送信できます。[`duplex`](/en-US/docs/Web/API/RequestInit#duplex) オプションに `"half"` を設定することで、`ReadableStream` を {{domxref("Window.fetch()", "fetch()")}} の呼び出しや {{domxref("Request")}} の [`body`](/ja/docs/Web/API/RequestInit#body) として渡すことができます。ストリーミングによるアップロードには HTTP/2 または HTTP/3 の接続が必要です。{{domxref("Request.body")}} および {{domxref("Request.duplex")}} プロパティもサポートしました ([Firefox bug 2089458](https://bugzil.la/2089458))。

### API

- [ウェブ暗号化 API](/ja/docs/Web/API/Web_Crypto_API) で、で、鍵形式の別名 [`raw-secret`](/ja/docs/Web/API/SubtleCrypto/importKey#raw_secret) および [`raw-public`](/ja/docs/Web/API/SubtleCrypto/importKey#raw_public) をサポートしました。これらは {{domxref("SubtleCrypto.importKey()")}}、{{domxref("SubtleCrypto.exportKey()")}}、{{domxref("SubtleCrypto.wrapKey()")}}、{{domxref("SubtleCrypto.unwrapKey()")}} の `format` 引数で使用できます ([Firefox bug 2086697](https://bugzil.la/2086697))。

#### DOM

- {{cssxref("@view-transition")}} アットルールを使用する [文書間のビュー遷移](/ja/docs/Web/API/View_Transition_API/Using#basic_mpa_view_transition) をサポートしました。
  これにより、複数ページアプリケーションでユーザーが同一オリジンの 2 つのページ間を移動するときに、ページの切り替えをアニメーション化します。
  アットルールの `types` 記述子で [ビュー遷移の型](/ja/docs/Web/API/View_Transition_API/Using_types#view-transition_を使用した、文書間をまたぐビュー遷移における型の活用) を設定して、ナビゲーションの種類に応じて異なるアニメーションを適用できます。
  {{domxref("Window.pageswap_event", "pageswap")}} および {{domxref("Window.pagereveal_event", "pagereveal")}} イベントを使用して、JavaScript でビュー遷移をカスタマイズできます。また、{{domxref("CSSViewTransitionRule")}} インターフェイスを使用してアットルールを調査できます ([Firefox bug 2088945](https://bugzil.la/2088945))。
- [Push API](/ja/docs/Web/API/Push_API) の一部として、宣言型ウェブプッシュをサポートしました。宣言型形式で送信されたプッシュメッセージは、サービスワーカーを通さずに通知として直接表示されます。ユーザーが通知をクリックすると、{{domxref("Notification.navigate", "navigate")}} の URL が開きます。また、`window.pushManager` が返す {{domxref("PushManager")}} オブジェクトにより、サービスワーカーを登録せずにプッシュ通知の購読を管理できます ([Firefox bug 1935325](https://bugzil.la/1935325))。
- マウスボタン 4 および 5 (存在する場合、通常はブラウザーの _戻る_ および _進む_ ボタン) は、デスクトップ版で {{domxref("Element/mousedown_event", "mousedown")}}、{{domxref("Element/mouseup_event", "mouseup")}}、{{domxref("Element/auxclick_event", "auxclick")}} イベントが発生するようになりました。{{domxref("MouseEvent.button")}} プロパティは、それぞれ `3` と `4` が設定されます。`mouseup` イベント (`auxclick` を除く) で {{domxref("Event.preventDefault()", "preventDefault()")}} を呼び出すと戻る・進むといったナビゲーションを抑止するため、これらのボタンを独自のアクションに使用できます ([Firefox bug 2073171](https://bugzil.la/2073171)、[Firefox bug 2094975](https://bugzil.la/2094975))。

#### Media、WebRTC、Web Audio

- {{domxref("RTCAudioSourceStats")}} の {{domxref("RTCAudioSourceStats.audioLevel", "audioLevel")}}、{{domxref("RTCAudioSourceStats.totalAudioEnergy", "totalAudioEnergy")}}、{{domxref("RTCAudioSourceStats.totalSamplesDuration", "totalSamplesDuration")}} プロパティをサポートしました。これらは、{{domxref("RTCPeerConnection")}} で送信中のローカルトラックから取り込んだ音声の音量や長さを報告します。これにより、たとえばマイクのレベルメーターを表示したり、音声が実際に送信されているかを確認したりできます。これらは、{{domxref("RTCPeerConnection.getStats()")}} が音声トラックに対して返す `media-source` 統計情報で確認できます ([Firefox bug 1728364](https://bugzil.la/1728364))。
- {{domxref("RTCPeerConnection.RTCPeerConnection", "RTCPeerConnection()")}} コンストラクターおよび {{domxref("RTCPeerConnection.setConfiguration()")}} の [`iceCandidatePoolSize`](/ja/docs/Web/API/RTCPeerConnection/RTCPeerConnection#icecandidatepoolsize) オプションをサポートしました。これは {{domxref("RTCPeerConnection.setLocalDescription()")}} が呼び出される前に ICE の候補を収集することで、接続をより早く確立できます ([Firefox bug 1529398](https://bugzil.la/1529398))。

#### 廃止

- {{domxref("Gamepad")}} インターフェイスで非標準の {{domxref("Gamepad.hand", "hand")}}、{{domxref("Gamepad.hapticActuators", "hapticActuators")}}、{{domxref("Gamepad.pose", "pose")}} プロパティが非推奨になり、使用するとコンソールで警告を表示するようになりました。これらのプロパティは Firefox のみサポートしており、将来のリリースで削除する予定です ([Firefox bug 2089662](https://bugzil.la/2089662)、[Firefox bug 2091012](https://bugzil.la/2091012))。

### WebDriver への適合 (WebDriver BiDi, Marionette)

#### WebDriver BiDi

- `session.new` にケイパビリティの照合を実装しました。Firefox は現在実行中のブラウザーに対して `browserName`、`browserVersion`、`platformName` のケイパビリティを確認して、それらが一致しない場合は `session not created` エラーを返します ([Firefox bug 1836288](https://bugzil.la/1836288))。

#### Marionette

- 以前は効果がなかった `marionette.navigate-after-click.enabled` および `marionette.navigate-after-click.timeout` の設定を修正しました。これらを使用して、要素をクリックした後に発生するナビゲーションの待機を無効にしたり、その待機時間を変更したりできるようになります ([Firefox bug 2086148](https://bugzil.la/2086148))。

## アドオン開発者向けの変更点一覧

- {{WebExtAPIRef("omnibox.setDefaultSuggestion")}} が {{jsxref("Promise")}} を返すようになりました。以前は `undefined` を返していました。この変更により Chrome との互換性が確保されます ([Firefox bug 2090052](https://bugzil.la/2090052))。

## 実験的なウェブ機能

以下の機能は Firefox 162 で導入しましたが、デフォルトで無効です。
これらを実験するには、`about:config` ページで適切な設定項目を検索して `true` に設定してください。
[実験的機能](/ja/docs/Mozilla/Firefox/Experimental_features) のページで、さらに多くの機能を確認できます。

- **`ident()` CSS 関数** (`layout.css.ident-function.enabled`): {{cssxref("ident_function", "ident()")}} CSS 関数は 1 つ以上の文字列、整数、識別子を 1 つの CSS 識別子にまとめます。たとえば、{{cssxref("var()")}} や {{cssxref("attr()")}} の値から名前を構築します。これは識別子を受け入れる CSS プロパティの値で使用できます。この機能は、Nightly においてデフォルトで有効です ([Firefox bug 2088337](https://bugzil.la/2088337))。
- **`inherit()` CSS 関数** (`layout.css.inherit-function.enabled`): [`inherit()`](/ja/docs/Web/CSS/Reference/Values/inherit_function) CSS 関数は、[カスタムプロパティ](/ja/docs/Web/CSS/Reference/Properties/--*) の親要素での計算値を返します。また、オプションでフォールバック値を受け入れます。たとえば `calc()` の内部に `inherit()` を入れ子にする場合に、親の値やフォールバック値から新たな値を導き出すことができます ([Firefox bug 2091710](https://bugzil.la/2091710))。
- **`random-item()` CSS 関数** (`layout.css.random-item.enabled`): {{cssxref("random-item")}} CSS 関数は、値のリストからランダムに 1 つの値を選択して、プロパティの値として使用します ([Firefox bug 2092915](https://bugzil.la/2092915))
- **`file:` URL に対する Cookie のブロック** (`network.cookie.blockFileScheme`): 新たな設定により、`file:` URL に対して Cookie がブロックされ、ローカルの HTML ファイルで Cookie の設定や読み取りを防止します。この機能は、Nightly においてデフォルトで有効です ([Firefox bug 2094146](https://bugzil.la/2094146))。
- **文書読み込みのプロミス** (`dom.document.load_promises.enabled`): `document.parsed`、`document.contentLoaded`、`document.loaded` プロパティをサポートしました。これらはそれぞれ、文書の解析が完了したとき、`DOMContentLoaded` が発生したとき、文書とそのサブリソースの読み込みが完了したときに解決する {{jsxref("Promise")}} を返します ([Firefox bug 2091511](https://bugzil.la/2091511))。
- **メディアソース拡張機能での MP3 音声** (`media.mediasource.mp3.enabled`): [メディアソース拡張機能](/ja/docs/Web/API/Media_Source_Extensions_API) で、MP3 を含む MPEG 音声 (`audio/mpeg` MIMEタイプ) をサポートしました。これにより {{domxref("MediaSource.isTypeSupported_static", "MediaSource.isTypeSupported()")}} および {{domxref("MediaSource.addSourceBuffer()")}} に、`codecs` パラメーターを指定せずに `audio/mpeg` を渡すことができます。また生の MP3 データを {{domxref("SourceBuffer")}} に追加できます。{{domxref("MediaCapabilities.decodingInfo()")}} も、`media-source` の設定として `audio/mpeg` を受け入れます。この機能は、Nightly においてデフォルトで有効です ([Firefox bug 1169485](https://bugzil.la/1169485)、[Firefox bug 2094470](https://bugzil.la/2094470))。
