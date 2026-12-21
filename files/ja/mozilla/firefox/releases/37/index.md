---
title: Firefox 37 開発者向けリリースノート
short-title: Firefox 37
slug: Mozilla/Firefox/Releases/37
l10n:
  sourceCommit: 83f4e64da466670c3700110da364546253eae127
---

Firefox 37 は、2015 年 3 月 31 日にリリースされました。この記事では、ウェブ開発者だけでなく、Firefox および Gecko 開発者、アドオン開発者に役立つ主な変更点をまとめています。

## ウェブ開発者向けの変更点一覧

### 開発者ツール

ハイライト:

- [ネットワークモニターのセキュリティパネル](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html#security)<sup>(英語)</sup>
- [インスペクターのアニメーションパネル](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/work_with_animations/index.html#firefox-37)<sup>(英語)</sup>
- WebIDE でカスタムビルドステップを実行できるようにする対応

[Firefox 36 から Firefox 37 の間に解決した開発ツール関連のバグ一覧](https://bugzilla.mozilla.org/buglist.cgi?resolution=FIXED&classification=Client%20Software&chfieldto=2015-01-12&chfield=resolution&query_format=advanced&chfieldfrom=2014-11-28&chfieldvalue=FIXED&bug_status=RESOLVED&bug_status=VERIFIED&component=Developer%20Tools&component=Developer%20Tools%3A%203D%20View&component=Developer%20Tools%3A%20Canvas%20Debugger&component=Developer%20Tools%3A%20Console&component=Developer%20Tools%3A%20Debugger&component=Developer%20Tools%3A%20Framework&component=Developer%20Tools%3A%20Graphic%20Commandline%20and%20Toolbar&component=Developer%20Tools%3A%20Inspector&component=Developer%20Tools%3A%20Memory&component=Developer%20Tools%3A%20Netmonitor&component=Developer%20Tools%3A%20Object%20Inspector&component=Developer%20Tools%3A%20Profiler&component=Developer%20Tools%3A%20Responsive%20Mode&component=Developer%20Tools%3A%20Scratchpad&component=Developer%20Tools%3A%20Source%20Editor&component=Developer%20Tools%3A%20Storage%20Inspector&component=Developer%20Tools%3A%20Style%20Editor&component=Developer%20Tools%3A%20Timeline&component=Developer%20Tools%3A%20User%20Stories&component=Developer%20Tools%3A%20Web%20Audio%20Editor&component=Developer%20Tools%3A%20WebGL%20Shader%20Editor&component=Developer%20Tools%3A%20WebIDE&product=Firefox&list_id=11892733)

### CSS

- `display: contents` をデフォルトで有効にしました ([Firefox バグ 1102374](https://bugzil.la/1102374) および [Firefox バグ 1105369](https://bugzil.la/1105369))。
- [段組みレイアウト](/ja/docs/Web/CSS/Guides/Multicol_layout/Using)が、`display: table-caption` を適用した要素で動作するようになりました ([Firefox バグ 1109571](https://bugzil.la/1109571))。
- テーブルセルの相対位置指定 (`position: relative`) を実装しました ([Firefox バグ 35168](https://bugzil.la/35168))。
- Quirks モードでの {{cssxref("empty-cells")}} の動作を削除しました。標準モードと同様に、デフォルトが `show` になります ([Firefox バグ 1020400](https://bugzil.la/1020400))。

### HTML

- リンクを新しいタブで開く場合でも、`<a rel="noreferrer">` が機能するようになりました ([Firefox バグ 1031264](https://bugzil.la/1031264))。
- `<input accept>` で、`'.'` の後に拡張子を記載する形式を受け入れるようになりました。これを指定するとファイル選択ダイアログをユーザーに提示するとき、指定した拡張子でフィルターします ([Firefox バグ 826176](https://bugzil.la/826176))。

### JavaScript

- {{jsxref("Map")}}、{{jsxref("Set")}}、{{jsxref("WeakMap")}}、{{jsxref("WeakSet")}} コンストラクターが、引数の反復可能オブジェクトが `null` の場合に無視するようになりました ([Firefox バグ 1092538](https://bugzil.la/1092538))。
- {{jsxref("Map")}}、{{jsxref("Set")}}、{{jsxref("WeakMap")}}、{{jsxref("WeakSet")}} コンストラクターで、モンキーパッチを使用した `prototype.set` または `prototype.add` に対応しました ([Firefox バグ 804279](https://bugzil.la/804279))。
- 非標準の `String.prototype.quote()` メソッドを削除しました ([Firefox バグ 1103181](https://bugzil.la/1103181))。
- {{jsxref("RegExp.prototype.flags")}} プロパティを実装しました ([Firefox バグ 1108467](https://bugzil.la/1108467))。
- {{jsxref("Array")}} のメソッドのいくつかを、[型付き配列](/ja/docs/Web/JavaScript/Guide/Typed_arrays)にも実装しました:
  - {{jsxref("TypedArray.every", "every()")}} および {{jsxref("TypedArray.some", "some()")}} メソッド ([Firefox バグ 1116390](https://bugzil.la/1116390))。
  - {{jsxref("TypedArray.find", "find()")}} および {{jsxref("TypedArray.findIndex", "findIndex()")}} メソッド ([Firefox バグ 1078975](https://bugzil.la/1078975))。
  - {{jsxref("TypedArray.fill", "fill()")}} メソッド ([Firefox バグ 1113722](https://bugzil.la/1113722))。
  - {{jsxref("TypedArray.indexOf", "indexOf()")}} および {{jsxref("TypedArray.lastIndexOf", "lastIndexOf()")}} メソッド ([Firefox バグ 1107601](https://bugzil.la/1107601))。
  - {{jsxref("TypedArray.join", "join()")}} メソッド ([Firefox バグ 1115817](https://bugzil.la/1115817))。
  - {{jsxref("TypedArray.reduce", "reduce()")}} および {{jsxref("TypedArray.reduceRight", "reduceRight()")}} メソッド ([Firefox バグ 1117350](https://bugzil.la/1117350))。
  - {{jsxref("TypedArray.reverse", "reverse()")}} メソッド ([Firefox バグ 1111516](https://bugzil.la/1111516))。
  - {{jsxref("TypedArray.keys", "keys()")}}、{{jsxref("TypedArray.values", "values()")}}、{{jsxref("TypedArray.entries", "entries()")}} メソッド ([Firefox バグ 1119217](https://bugzil.la/1119217))。

- ES2015 {{jsxref("Proxy")}} の [`enumerate` トラップ](/ja/docs/Web/JavaScript/Reference/Statements/for...in)を実装しました ([Firefox バグ 783829](https://bugzil.la/783829))。
- ES2015 仕様に基づき、{{jsxref("Function.length")}} プロパティの `configurable` 属性を `true` に変更しました ([Firefox バグ 911142](https://bugzil.la/911142))。
- [ParallelJS (PJS)](https://web.archive.org/web/20161113115816/http://wiki.ecmascript.org/doku.php?id=strawman:data_parallelism) の開発を中止しました。将来性が乏しいこと、関心が薄いこと、コードが複雑であることが理由です。`Array.prototype.mapPar`、`filterPar`、`reducePar` メソッドを含む、Nightly チャンネルのみで有効であった実験的な実装は完全に削除しました。

### インターフェイス/API/DOM

- {{domxref("StereoPannerNode")}} [Web Audio](/ja/docs/Web/API/Web_Audio_API) ノードを実装しました ([Firefox バグ 1100349](https://bugzil.la/1100349))。
- {{jsxref("Promise")}} ベースの {{domxref("OfflineAudioContext")}} が使用できるようになりました ([Firefox バグ 1087944](https://bugzil.la/1087944))。
- デフォルトでは有効になっていない[サービスワーカー](/ja/docs/Web/API/Service_Worker_API)の実験的な実装を進めています。{{domxref("ServiceWorkerRegistration/update", "ServiceWorkerGlobalScope.update()")}} を実装しました ([Firefox バグ 1065366](https://bugzil.la/1065366))。
- [ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)で [IndexedDB API](/ja/docs/Web/API/IndexedDB_API) を使用できるようになりました ([Firefox バグ 701634](https://bugzil.la/701634))。
- WebGL 2.0 の実験的な実装を進めています。
  - バッファーオブジェクトへのアクセス機能を提供する、{{domxref("WebGL2RenderingContext.getBufferSubData()")}} メソッドを実装しました ([Firefox バグ 1048731](https://bugzil.la/1048731))。

- 進化を続ける WebRTC 仕様に合わせ、複数の URL を指定できるよう、`RTCIceServer.urls` を推奨し、`RTCIceServer.url` を非推奨にしました。
- `KeyboardEvent.key` のキー名の一部を、[最新の DOM Level 3 Events 仕様](https://w3c.github.io/DOM-Level-3-Events-key/)に準拠するよう変更しました。[MDN の `KeyboardEvent.key` の値一覧表](/ja/docs/Web/API/UI_Events/Keyboard_event_key_values)をご覧ください。これらのキー名を変更するメタバグは [Firefox バグ 900372](https://bugzil.la/900372)です。
- {{domxref("console")}} インターフェイスが {{domxref("ServiceWorker")}} および {{domxref("SharedWorker")}} で動作するようになりました。以前は使用できましたが、動作しない状態でした ([Firefox バグ 1058644](https://bugzil.la/1058644))。
- {{domxref("KeyboardEvent.key")}} の値が、`英数` (`Eisu`) キーが押されたときに誤って `"RomanCharacters"` と報告されていましたが、正しく `"Eisu"` を返すようになりました。

### MathML

_変更なし。_

### SVG

- SVG2 の `<marker orient="auto-start-reverse">` を実装しました ([Firefox バグ 1107584](https://bugzil.la/1107584))。

### Audio/Video

_変更なし。_

## ネットワーク

- サーバーが対応している場合、WebSockets が `permessage` 圧縮方式に対応しました ([Firefox バグ 792831](https://bugzil.la/792831))。

## セキュリティ

- SSL 3.0 や RC4 などの弱いプロトコルや暗号方式を使用しているサイトに警告するため、それらが使用されたことをコンソールに記録するようになりました ([Firefox バグ 1092835](https://bugzil.la/1092835))。
- [CSP](/ja/docs/Web/HTTP/Guides/CSP) 1.1 の `referrer` [ディレクティブ](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)に対応しました ([Firefox バグ 965727](https://bugzil.la/965727))。

## アドオン開発者と Mozilla 開発者向けの変更点

### Add-on SDK

_変更なし。_

### XUL

_変更なし。_
