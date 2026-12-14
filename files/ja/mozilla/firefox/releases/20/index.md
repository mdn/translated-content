---
title: Firefox 20 開発者向けリリースノート
short-title: Firefox 20
slug: Mozilla/Firefox/Releases/20
l10n:
  sourceCommit: c61fd478259d34aa4fd6ac4cbf9b7d64a78aff43
---

Firefox 20 は、米国時間 2013 年 4 月 2 日にリリースされました。このページでは、開発者に影響する Firefox 20 の変更点をまとめています。

## ウェブ開発者向けの変更点一覧

### HTML

- {{HTMLElement("a")}} 要素および {{HTMLElement("area")}} 要素で [`download`](/ja/docs/Web/HTML/Reference/Elements/a#download) 属性に対応しました（[Firefox バグ 676619](https://bugzil.la/676619)）。
- [グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes) [`dir`](/ja/docs/Web/HTML/Reference/Global_attributes/dir) の値 `auto` を実装しました（[Firefox バグ 548206](https://bugzil.la/548206)）。
- [グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes) `contextmenu` が Android 版 Firefox で動作するようになりました（[Firefox バグ 736321](https://bugzil.la/736321)）。

### JavaScript

- Harmony (ECMAScript 2015) の草案に最近追加された `WeakMap.prototype.clear()` メソッドに対応しました（[Firefox バグ 814562](https://bugzil.la/814562)）。
- C 言語形式の 32 ビット乗算関数である [`Math.imul()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Math/imul) メソッドに対応しました。これは Harmony (ECMAScript 2015) で提案されていますが、まだ採用されておらず、標準外です（[Firefox バグ 808148](https://bugzil.la/808148)）。
- Kinetic 3.x を使ってドラッグ可能なテキストを扱うウェブアプリは、Canvas バックエンドに Cairo を使用していても動作するようになりました（[Firefox バグ 835064](https://bugzil.la/835064)）。
- [`for each...in`](/ja/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features#文) 文は非推奨になったため、使用すべきではありません。新しい [`for...of`](/ja/docs/Web/JavaScript/Reference/Statements/for...of) 文の使用を検討してください（[Firefox バグ 804834](https://bugzil.la/804834)）。
- {{jsxref("Map.prototype.keys()")}}、{{jsxref("Map.prototype.values()")}}、{{jsxref("Map.prototype.entries()")}} に対応しました（[Firefox バグ 817368](https://bugzil.la/817368)）。

### CSS

- [CSS フレックスボックス](/ja/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts) は、ベータ版を除くプレリリースビルドでデフォルトで有効になりました。リリースビルドとベータ版では、about:config の `layout.css.flexbox.enabled` 設定を `true` にすると有効にできます。
- [`mask-type`](/ja/docs/Web/CSS/Reference/Properties/mask-type) プロパティに対応しました（[Firefox バグ 793617](https://bugzil.la/793617)）。
- {{cssxref(":scope")}} 擬似クラスに実験的に対応しました。この機能は Aurora と Nightly ではデフォルトで有効です。リリースビルドとベータ版では、about:config の `layout.css.scope-pseudo.enabled` 設定を `true` にすると有効にできます（[Firefox バグ 648722](https://bugzil.la/648722)）。

### DOM/API

- {{domxref("HTMLMediaElement")}} の `playbackRate` プロパティに読み書きの両方で対応し、ピッチ補正も利用できるようになりました。ピッチ補正は `mozPreservesPitch` プロパティで制御できます（[Firefox バグ 495040](https://bugzil.la/495040)）。
- CSSOM: 新しい {{domxref("CSSGroupingRule")}} と {{domxref("CSSConditionRule")}} に対応しました（[Firefox バグ 814907](https://bugzil.la/814907)）。
- CSSOM: {{domxref("CSSRule")}} の定数 `CSSRule.MOZ_KEYFRAME_RULE` と `CSSRule.MOZ_KEYFRAMES_RULE` の接頭辞が外れ、それぞれ `CSSRule.KEYFRAME_RULE` と `CSSRule.KEYFRAMES_RULE` になりました。ウェブ開発者のコード移行を支援するため、接頭辞付きの定数も一時的に残されています（[Firefox バグ 816431](https://bugzil.la/816431)）。
- CSSOM: {{domxref("CSSMediaRule")}} の `conditionText` の値を設定できるようになりました（[Firefox バグ 815021](https://bugzil.la/815021)）。
- {{domxref("DOMParser")}} の `parseFromStream` メソッドと `parseFromBuffer` メソッドがウェブコンテンツから利用できなくなりました（[Firefox バグ 816410](https://bugzil.la/816410)）。
- [`XMLSerializer`](/ja/docs/Web/API/XMLSerializer) の `serializeToStream` メソッドがウェブコンテンツから利用できなくなりました（[Firefox バグ 816410](https://bugzil.la/816410)）。
- {{domxref("TextDecoder")}} と {{domxref("TextEncoder")}} の各インターフェイスがウェブワーカーで利用可能になりました（[Firefox バグ 795542](https://bugzil.la/795542)）。
- デフォルトでは無効の `layout.css.supports-rule.enabled` 設定を有効にすると、`CSS.supports()` メソッドに対応します（[Firefox バグ 779917](https://bugzil.la/779917)）。
- `UndoManager` に対応しました（[Firefox バグ 617532](https://bugzil.la/617532)）。
- CSSOM で {{domxref("Document.caretPositionFromPoint()")}} メソッドを実装しました。このメソッドは {{domxref("CaretPosition")}} を返します。
- {{domxref("HTMLTableRowElement.insertCell()")}} メソッドと {{domxref("HTMLTableElement.insertRow()")}} メソッドの `index` 引数が、HTML 仕様に従って省略可能になりました。
- {{domxref("Navigator.getUserMedia")}} は、接頭辞付きの `Navigator.mozGetUserMedia` としてデフォルトで有効になりました。
- {{domxref("Window.postMessage")}} の第三引数 `transfer`（省略可能）に対応しました。この引数により、一連の[移譲可能オブジェクト](/ja/docs/Web/API/Web_Workers_API/Transferable_objects)を宛先に移譲できます（[Firefox バグ 822094](https://bugzil.la/822094)）。
- 標準外の {{domxref("Window.sizeToContent()")}} メソッドが最小サイズを制限するようになりました。これにより、ユーザーが操作できなくなるほど小さいサイズにウィンドウを縮められなくなりました（[Firefox バグ 764240](https://bugzil.la/764240)）。
- `overlay`、`color-burn`、`hue` などのブレンドモードが、Canvas の {{domxref("CanvasRenderingContext2D.globalCompositeOperation")}} プロパティに追加されました（[Firefox バグ 748433](https://bugzil.la/748433)）。
- [`window.indexedDB`](/ja/docs/Web/API/Window/indexedDB) の接頭辞付き版である `window.mozIndexedDB` が Gecko に再導入されました。これは、単純なブラウザー間接頭辞判定（例: `var indexedDB = window.indexedDB || window.webkitIndexedDB …`）を行っても Firefox で動作が壊れないようにするためです。より適切な方法は `window.indexedDB = window.indexedDB || window.webkitIndexedDB …` とすることです（[Firefox バグ 770844](https://bugzil.la/770844)）。

### SVG

- SVG2 から削除されたことに伴い、{{domxref("SVGSVGElement")}} から `contentScriptType` と `contentStyleType` プロパティの実装が削除されました（[Firefox バグ 819731](https://bugzil.la/819731)）。

### MathML

- MathML の作成者が文書中の `"invalid-markup"` エラーをデバッグしやすくなるよう、MathML の構文解析エラー（子要素の過不足など）や、非推奨の属性および誤った属性値に関する警告が[エラーコンソール](/ja/docs/Error_Console)に表示されるようになりました。
- `scriptminsize` 属性が単位のない値やパーセント値を受け入れるようになりました。これらはデフォルト値（`8pt`）に対する倍数として解釈されます。
- `mathsize` 属性と `fontsize` 属性も単位のない値を受け入れるようになりました。これらの値はデフォルト値に掛けられます。

## アドオン開発者と Mozilla 開発者向けの変更点

- ECMAScript for XML (E4X) はすべての `chrome` および `content` スクリプトで無効になりました。`content` では先に Firefox 17 で無効にしており、Firefox 21 では完全に削除されます。代わりに `DOMParser` / `DOMSerializer` または非ネイティブの JXON アルゴリズムを使用してください。
- `nsIDOMParserJS` インターフェイスを削除しました（[Firefox バグ 816410](https://bugzil.la/816410)）。代替として `nsIDOMParser` をご覧ください。
- コンテンツ設定: `nsIContentPrefService` インターフェイスは非推奨になり、非同期の `nsIContentPrefService2` ストレージ API が実装されました。
- `nsIProfile` と `nsIProfileChangeStatus` の各インターフェイス、および Firefox 導入前のプロファイル管理システムを支えていたコードが削除されました。これらのインターフェイスはおそらく使用していないはずですが、使用している場合は使用をやめてください。これにより、無効になったプロファイル管理システムの一部が終了処理を妨げることを防ぎます。
- `nsIEventSource` インターフェイスは削除されました（[Firefox バグ 819639](https://bugzil.la/819639)）。

## 関連情報

- [Firefox 20 リリースノート](https://website-archive.mozilla.org/www.mozilla.org/firefox_releasenotes/en-us/firefox/20.0/releasenotes/)
- [Firefox 20 アドオン互換性情報](https://blog.mozilla.org/addons/2013/03/20/compatibility-for-firefox-20/)
