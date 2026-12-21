---
title: Firefox 38 開発者向けリリースノート
short-title: Firefox 38
slug: Mozilla/Firefox/Releases/38
l10n:
  sourceCommit: 2eb88572e8e972bb87a446f17a4a9a23de0108b5
---

Firefox 38 は、2015 年 5 月 12 日にリリースされました。この記事では、ウェブ開発者だけでなく、Firefox および Gecko 開発者、アドオン開発者に役立つ主な変更点をまとめています。

## ウェブ開発者向けの変更点一覧

### 開発者ツール

ハイライト:

- [ウェブオーディオエディターで音声ノードをバイパス](https://firefox-source-docs.mozilla.org/devtools-user/web_audio_editor/index.html#bypassing-nodes)<sup>(英語)</sup>
- [ウェブコンソールの "copy" コマンド](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html#helper-commands)<sup>(英語)</sup>
- [ウェブコンソールで XMLHttpRequest をハイライトおよびフィルター](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html#xhr)<sup>(英語)</sup>
- [デバッガーで最適化のため除外された変数を確認](https://firefox-source-docs.mozilla.org/devtools-user/debugger/how_to/set_watch_expressions/index.html)<sup>(英語)</sup>
- [ネットワークモニターでセキュリティの警告を確認](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html#security)<sup>(英語)</sup>
- [ネットワークモニターで転送サイズを確認](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html#network-request-fields)<sup>(英語)</sup>
- [ページ内のすべてのアニメーションを再生/停止](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/work_with_animations/index.html#animations-view)<sup>(英語)</sup>

[Firefox 37 から Firefox 38 の間に解決した開発ツール関連のバグ一覧](https://bugzilla.mozilla.org/buglist.cgi?resolution=FIXED&classification=Client%20Software&chfieldto=2015-02-23&query_format=advanced&chfield=resolution&chfieldfrom=2015-01-12&chfieldvalue=FIXED&bug_status=RESOLVED&bug_status=VERIFIED&component=Developer%20Tools&component=Developer%20Tools%3A%203D%20View&component=Developer%20Tools%3A%20Canvas%20Debugger&component=Developer%20Tools%3A%20Console&component=Developer%20Tools%3A%20Debugger&component=Developer%20Tools%3A%20Framework&component=Developer%20Tools%3A%20Graphic%20Commandline%20and%20Toolbar&component=Developer%20Tools%3A%20Inspector&component=Developer%20Tools%3A%20Memory&component=Developer%20Tools%3A%20Netmonitor&component=Developer%20Tools%3A%20Object%20Inspector&component=Developer%20Tools%3A%20Profiler&component=Developer%20Tools%3A%20Responsive%20Mode&component=Developer%20Tools%3A%20Scratchpad&component=Developer%20Tools%3A%20Source%20Editor&component=Developer%20Tools%3A%20Storage%20Inspector&component=Developer%20Tools%3A%20Style%20Editor&component=Developer%20Tools%3A%20Timeline&component=Developer%20Tools%3A%20User%20Stories&component=Developer%20Tools%3A%20Web%20Audio%20Editor&component=Developer%20Tools%3A%20WebGL%20Shader%20Editor&component=Developer%20Tools%3A%20WebIDE&product=Firefox&list_id=12076303).

### CSS

- {{cssxref("ruby-position")}} および {{cssxref("ruby-align")}} の対応を追加し、デフォルトで利用できるようにしました ([Firefox バグ 1055676](https://bugzil.la/1055676)、[Firefox バグ 1123917](https://bugzil.la/1123917)、[Firefox バグ 1039006](https://bugzil.la/1039006))。
- カスタム要素向けに `:unresolved` 擬似クラスを実装しました ([Firefox バグ 1111633](https://bugzil.la/1111633))。
- 最近の仕様変更に合わせて、定義済みスタイルの {{cssxref("list-style-type", "ethiopic-numeric")}} の接尾辞にドットではなく空白文字を使用するようになりました ([Firefox バグ 1120721](https://bugzil.la/1120721))。
- インライン要素と、それらを分割するブロック要素の両方で生成されたコンテンツ ({{cssxref("::before")}} と {{cssxref("::after")}} による) の CSS トランジションが、仕様で要求されるとおりに開始するようになりました ([Firefox バグ 1110277](https://bugzil.la/1110277))。
- CSS 論理プロパティの実装が大幅に進展しました。以下のプロパティは `layout.css.vertical-text.enabled` フラグで利用できます (デフォルトは `false`)。
  - {{cssxref("width")}} および {{cssxref("height")}} の書字方向に依存しない同等のプロパティ: {{cssxref("block-size")}} および {{cssxref("inline-size")}} ([Firefox バグ 1117983](https://bugzil.la/1117983))。
  - {{cssxref("min-width")}} および {{cssxref("min-height")}} の書字方向に依存しない同等のプロパティ: {{cssxref("min-block-size")}} および {{cssxref("min-inline-size")}} ([Firefox バグ 1117983](https://bugzil.la/1117983))。
  - {{cssxref("max-width")}} および {{cssxref("max-height")}} の書字方向に依存しない同等のプロパティ: {{cssxref("max-block-size")}} および {{cssxref("max-inline-size")}} ([Firefox バグ 1117983](https://bugzil.la/1117983))。
  - {{cssxref("margin-top")}}、{{cssxref("margin-right")}}、{{cssxref("margin-bottom")}}、{{cssxref("margin-left")}} の書字方向に依存しない同等のプロパティ: {{cssxref("margin-block-start")}}、{{cssxref("margin-block-end")}}、{{cssxref("margin-inline-start")}}、{{cssxref("margin-inline-end")}} ([Firefox バグ 649142](https://bugzil.la/649142))。
  - {{cssxref("padding-top")}}、{{cssxref("padding-right")}}、{{cssxref("padding-bottom")}}、{{cssxref("padding-left")}} の書字方向に依存しない同等のプロパティ: {{cssxref("padding-block-start")}}、{{cssxref("padding-block-end")}}、{{cssxref("padding-inline-start")}}、{{cssxref("padding-inline-end")}} ([Firefox バグ 649142](https://bugzil.la/649142))。
  - {{cssxref("border-top")}}、{{cssxref("border-right")}}、{{cssxref("border-bottom")}}、{{cssxref("border-left")}} と、それぞれの幅、スタイル、色の個別指定プロパティの書字方向に依存しない同等のプロパティ: {{cssxref("border-block-start")}}、{{cssxref("border-block-start-width")}}、{{cssxref("border-block-start-style")}}、{{cssxref("border-block-start-color")}}、{{cssxref("border-block-end")}}、{{cssxref("border-block-end-width")}}、{{cssxref("border-block-end-style")}}、{{cssxref("border-block-end-color")}}、{{cssxref("border-inline-start")}}、{{cssxref("border-inline-start-width")}}、{{cssxref("border-inline-start-style")}}、{{cssxref("border-inline-start-color")}}、{{cssxref("border-inline-end")}}、{{cssxref("border-inline-end-width")}}、{{cssxref("border-inline-end-style")}}、{{cssxref("border-inline-end-color")}} ([Firefox バグ 649142](https://bugzil.la/649142))。
  - {{cssxref("top")}}、{{cssxref("right")}}、{{cssxref("bottom")}}、{{cssxref("left")}} の書字方向に依存しない同等のプロパティ: {{cssxref("inset-block-start")}}、`offset-block-end`、`offset-inline-start`、`offset-inline-end` ([Firefox バグ 1120283](https://bugzil.la/1120283))。

- ブラウザー間で相互運用可能な動作を目指し、最近の仕様変更に合わせて [CSS トランジション](/ja/docs/Web/CSS/Guides/Transitions/Using)の開始方法を変更しました ([Firefox バグ 960465](https://bugzil.la/960465))。

### HTML

- イベントターゲットとラベルの間に対話型コンテンツがある場合、{{HTMLElement("label")}} 要素がラベルのターゲット要素へイベントを発生させないようになりました ([Firefox バグ 229925](https://bugzil.la/229925))。
- {{HTMLElement("picture")}} 要素をデフォルトで有効にしました ([Firefox バグ 1017875](https://bugzil.la/1017875))。
- コンテキストメニューまたは中クリックによるナビゲーションで `<meta name="referrer">` に対応しました ([Firefox バグ 1113431](https://bugzil.la/1113431))。

### JavaScript

- {{jsxref("Generator/return", "Generator.prototype.return()")}} を実装しました ([Firefox バグ 1115868](https://bugzil.la/1115868))。
- 残余引数を持つセッターが {{jsxref("SyntaxError")}} を発生させるようになりました ([Firefox バグ 1089632](https://bugzil.la/1089632))。
- 関数の {{jsxref("Function/name", "name")}} プロパティを構成可能にしました ([Firefox バグ 1084019](https://bugzil.la/1084019))。
- {{jsxref("Array")}} のメソッドのいくつかを[型付き配列](/ja/docs/Web/JavaScript/Guide/Typed_arrays)でも実装しました。
  - {{jsxref("TypedArray.of", "of()")}} および {{jsxref("TypedArray.from", "from()")}} メソッド ([Firefox バグ 896608](https://bugzil.la/896608))。
  - {{jsxref("TypedArray.forEach", "forEach()")}} メソッド ([Firefox バグ 1107645](https://bugzil.la/1107645))。
  - {{jsxref("TypedArray.filter", "filter()")}} および {{jsxref("TypedArray.map", "map()")}} メソッド ([Firefox バグ 1121936](https://bugzil.la/1121936))。
  - {{jsxref("TypedArray.slice", "slice()")}} メソッド ([Firefox バグ 1121935](https://bugzil.la/1121935))。

- 残余引数がある場合、引数名の重複を許可しなくなりました ([Firefox バグ 1096376](https://bugzil.la/1096376))。
- アロー関数で引数名の重複を許可しなくなりました ([Firefox バグ 1096377](https://bugzil.la/1096377))。
- 簡潔なメソッド定義で引数名の重複を許可しなくなりました ([Firefox バグ 1096378](https://bugzil.la/1096378))。
- {{jsxref("Map")}}、{{jsxref("Set")}}、{{jsxref("WeakMap")}} コンストラクターを {{jsxref("new")}} なしで呼び出すと警告を表示するようになりました ([Firefox バグ 1108930](https://bugzil.la/1108930))。
- `key` 引数がオブジェクトでない場合、{{jsxref("WeakMap")}} オブジェクトの {{jsxref("WeakMap.get", "get")}}、{{jsxref("WeakMap.has", "has")}}、{{jsxref("WeakMap.delete", "delete")}} メソッドが例外を発生させないようになりました ([Firefox バグ 1127827](https://bugzil.la/1127827))。
- {{jsxref("WeakMap.prototype.get()")}} の省略可能な標準外の第 2 引数 `fallback` を削除しました ([Firefox バグ 1127827](https://bugzil.la/1127827))。
- [ジェネレーターメソッド](/ja/docs/Web/JavaScript/Reference/Functions/Method_definitions)を定義するとき、`set` および `get` を有効な名前として扱うようになりました ([Firefox バグ 1073809](https://bugzil.la/1073809))。
- 空の正規表現に対して {{jsxref("RegExp.prototype.source")}} が空文字列ではなく `"(?:)"` を返すようになりました ([Firefox バグ 1130798](https://bugzil.la/1130798))。
- {{jsxref("RegExp.prototype.source")}} および {{jsxref("RegExp.prototype.toString()")}} が正規表現パターンを適切にエスケープするようになりました (例えば改行文字 `"\n"`) ([Firefox バグ 1130860](https://bugzil.la/1130860))。
- {{jsxref("RegExp")}} の {{jsxref("RegExp.global", "global")}}、{{jsxref("RegExp.ignoreCase", "ignoreCase")}}、{{jsxref("RegExp.multiline", "multiline")}}、{{jsxref("RegExp.sticky", "sticky")}} プロパティは、`RegExp` インスタンスの固有データプロパティからプロトタイプのアクセサープロパティに変更されました ([Firefox バグ 1120169](https://bugzil.la/1120169))。
- {{jsxref("RegExp.prototype.source")}} プロパティは、`RegExp` インスタンスの固有データプロパティからプロトタイプのアクセサープロパティに変更されました ([Firefox バグ 1120169](https://bugzil.la/1120169))。[Firefox バグ 1150297](https://bugzil.la/1150297)のため、リリース版以外でのみ利用できます。
- {{jsxref("Function.prototype.toString()")}} が {{jsxref("Proxy")}} オブジェクトに対して例外を発生させるようになりました ([Firefox バグ 1100936](https://bugzil.la/1100936))。

### インターフェイス/API/DOM

- Fetch API の {{domxref("Window/fetch", "fetch()")}} メソッドを実装しました ([Firefox バグ 1039846](https://bugzil.la/1039846))。
- {{domxref("BroadcastChannel")}} API を実装し、[ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)で使用できるようにしました ([Firefox バグ 966439](https://bugzil.la/966439)、[Firefox バグ 1121420](https://bugzil.la/1121420))。
- Console API を[ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)で使用できるようになりました。
- `CanvasRenderingContext2D.clearHitRegions()` を実装しました ([Firefox バグ 1119527](https://bugzil.la/1119527))。
- {{domxref("KeyboardEvent.location")}} の定数 `DOM_KEY_LOCATION_MOBILE` および `DOM_KEY_LOCATION_JOYSTICK` を削除しました。DOM Level 3 仕様から削除されたためです ([Firefox バグ 936313](https://bugzil.la/936313))。
- {{domxref("KeyboardEvent.code")}} をリリースビルドで使用できるようになりました。以前はプレリリースビルドでのみ使用できました ([Firefox バグ 1126673](https://bugzil.la/1126673))。
- Linux の Sun キーボード、Android、Firefox OS の特殊キーを {{domxref("KeyboardEvent.code")}} がサポートするようになりました ([Firefox バグ 1020139](https://bugzil.la/1020139))。
- {{domxref("TextEncoder.TextEncoder", "TextEncoder()")}} コンストラクターを仕様に合わせて変更しました。無効な引数を渡した場合、誤って {{jsxref("TypeError")}} を発生させるのではなく、{{jsxref("RangeError")}} の {{domxref("DOMException")}} を発生させるようになりました ([Firefox バグ 1125766](https://bugzil.la/1125766))。
- {{domxref("Performance.mark()")}}、{{domxref("Performance.clearMarks()")}}、{{domxref("Performance.measure()")}}、{{domxref("Performance.clearMeasures()")}} を追加した User Timing API を実装しました ([Firefox バグ 782751](https://bugzil.la/782751))。
- {{domxref("Window.indexedDB", "indexedDB")}} の接頭辞付きバージョンである `mozIndexedDB` を削除しました ([Firefox バグ 975699](https://bugzil.la/975699))。
- {{domxref("Document/DOMContentLoaded_event", "DOMContentLoaded")}} イベントをキャンセルできないようにしました ([Firefox バグ 1134559](https://bugzil.la/1134559))。
- [ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)で [WebSocket](/ja/docs/Web/API/WebSockets_API) を使用できるようになりました ([Firefox バグ 504553](https://bugzil.la/504553))。
- {{domxref("XMLHttpRequest.open()")}} を呼び出す前に、{{domxref("XMLHttpRequest.responseType")}} プロパティと {{domxref("XMLHttpRequest.withCredentials")}} プロパティを設定できるようになりました ([Firefox バグ 707484](https://bugzil.la/707484))。

### MathML

_変更なし。_

### SVG

_変更なし。_

### Audio/Video

_変更なし。_

## ネットワーク

_変更なし。_

## セキュリティ

- Firefox では、ログインフォームを扱うときに [`autocomplete=false`](/ja/docs/Web/HTML/Reference/Elements/input#autocomplete) 属性を無視するようになりました ([Firefox バグ 1025703](https://bugzil.la/1025703))。これは、パスワードマネージャーがより確実に動作できるようにして、より安全なパスワードの使用を促進するためです。
- 許可リストに明示的に登録されたウェブサイトを除き、TLS 使用時に RC4 を無効にしました。この許可リストは、ウェブサイト側で問題が修正されるまでの暫定措置です ([Firefox バグ 1124039](https://bugzil.la/1124039))。この代替動作は設定項目 `security.tls.unrestricted_rc4_fallback` で制御され、現時点ではデフォルトで `true` です ([Firefox バグ 1138882](https://bugzil.la/1138882))。
- 動作するために安全でないバージョンの TLS へ代替される必要があるウェブサイトを、ハードコードされた許可リストに登録しました。このリストは徐々に縮小されます ([Firefox バグ 1114816](https://bugzil.la/1114816))。`security.tls.insecure_fallback_hosts.use_static_list` を `false` に設定すると、許可リストを無効化できます。

## アドオン開発者と Mozilla 開発者向けの変更点

### Add-on SDK

#### ハイライト

- `sdk/context-menu@2` を実装しました ([Firefox バグ 1070952](https://bugzil.la/1070952))。
- `sdk/addon/bootstrap` を実装しました ([Firefox バグ 1075541](https://bugzil.la/1075541))。
- `sdk/windows/loader` を削除しました ([Firefox バグ 970135](https://bugzil.la/970135))。
- Linux での既定言語検出を修正しました ([Firefox バグ 1114712](https://bugzil.la/1114712))。
- `toolkit/loader` にオプトインモジュールの互換性確認機能を追加しました。これはすべての jpm アドオンで有効です ([Firefox バグ 1037235](https://bugzil.la/1037235))。

#### Electrolysis (E10s) 更新

- `sdk/page-worker` の e10s 更新 ([Firefox バグ 1116004](https://bugzil.la/1116004))。
- `sdk/content/worker` の e10s 更新 ([Firefox バグ 1116544](https://bugzil.la/1116544))。
- `sdk/tabs` の e10s 更新 ([Firefox バグ 1033838](https://bugzil.la/1033838))。

#### 詳細

- [Firefox 37 から Firefox 38 の間に行われた GitHub コミット](https://github.com/mozilla/addon-sdk/compare/firefox37...firefox38).

### XUL

_変更なし。_

### JavaScript コードモジュール

#### Downloads.jsm

- [`DownloadTarget`](https://web.archive.org/web/20210623121639/https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/Downloads.jsm/DownloadTarget)<sup>(英語)</sup> オブジェクトに `exists` および `size` プロパティを追加しました。これにより、ダウンロード対象ファイルがディスク上に存在するか、ファイルサイズを確認できます。また、これらの値を更新するための新しい `refresh()` メソッドがあります。

### XPCOM

- `"@mozilla.org/network/atomic-file-output-stream;1"` および `"@mozilla.org/network/safe-file-output-stream;1"` は、`PR_TRUNCATE` なしで `PR_APPEND` が渡された場合に例外を発生させるようになりました ([Firefox バグ 1117580](https://bugzil.la/1117580))。
- `nsICompositionStringSynthesizer` および `nsIDOMWindowUtils.sendCompositionEvent()` を削除しました。代わりに `nsITextInputProcessor` を使用してください ([Firefox バグ 917322](https://bugzil.la/917322))。
- `nsIDOMWindowUtils.sendKeyEvent()` を非推奨にしました。代わりに `nsITextInputProcessor` を使用してください ([Firefox バグ 1119609](https://bugzil.la/1119609))。
