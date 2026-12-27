---
title: Firefox 55 開発者向けリリースノート
short-title: Firefox 55
slug: Mozilla/Firefox/Releases/55
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

Firefox 55 は、米国時間 2017 年 8 月 8 日にリリースされました。このページでは、開発者に影響する Firefox 55 の変更点をまとめています。

## ウェブ開発者向けの変更点一覧

### 開発者ツール

- ネットワークリクエストを、列の値や他のプロパティでフィルタリングできるようになりました ([Firefox バグ 1041895](https://bugzil.la/1041895)、[Firefox バグ 1354508](https://bugzil.la/1354508)、[Firefox バグ 1354507](https://bugzil.la/1354507))。また、正規表現を使用してフィルタリングできるようになりました ([Firefox バグ 1354495](https://bugzil.la/1354495))。
- [ネットワークモニター](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html)<sup>(英語)</sup> で列を隠したり表示したりできるようになりました ([Firefox バグ 862855](https://bugzil.la/862855))。
- ネットワークモニターにリモート IP ([Firefox バグ 1344523](https://bugzil.la/1344523))、プロトコル ([Firefox バグ 1345489](https://bugzil.la/1345489))、スキーム ([Firefox バグ 1356867](https://bugzil.la/1356867))、Cookie および Set-Cookies ([Firefox バグ 1356869](https://bugzil.la/1356869)) の列を追加しました。
- {{HTTPHeader("SourceMap")}} HTTP ヘッダーに対応しました (以前のバージョンでは、非推奨である `X-SourceMap` ヘッダーに対応していました。[Firefox バグ 1346936](https://bugzil.la/1346936))。

### HTML

- [`contenteditable`](/ja/docs/Web/HTML/Reference/Global_attributes/contenteditable) を `true` に設定した要素で、テキストの別の行を分けるために {{htmlelement("div")}} 要素を使用するようになりました。これは、他の現行ブラウザーに Firefox を合わせるためです ([Firefox バグ 1297414](https://bugzil.la/1297414))。
- Nightly で、`dom.forms.datetime` をデフォルトで有効化しました ([Firefox バグ 1366188](https://bugzil.la/1366188))。

### CSS

- {{cssxref("transform-box")}} プロパティをデフォルトで有効化しました ([Firefox バグ 1208550](https://bugzil.la/1208550))。
- `frames()` タイミング関数を実装しました ([Firefox バグ 1248340](https://bugzil.la/1248340))。
- {{cssxref("text-justify")}} プロパティを実装しました ([Firefox バグ 1343512](https://bugzil.la/1343512), [Firefox バグ 276079](https://bugzil.la/276079)).
- \[css-grid] の {{cssxref("repeat", "repeat()")}} 内で、{{cssxref("fit-content")}} が意図せず clamp サイズ全体の領域を確保してしまう問題を修正しました ([Firefox バグ 1359060](https://bugzil.la/1359060))。
- {{cssxref("float")}} / {{cssxref("clear")}} の論理値 `inline-start` および `inline-end` は、以前から実装していましたが Release チャンネルでは無効化していました。これを、すべてのチャンネルにおいてデフォルトで有効化しました ([Firefox バグ 1253919](https://bugzil.la/1253919))。
- 設定項目 `layout.css.variables.enabled` を完全に削除しました。[CSS 変数](/ja/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties) の機能は常にデフォルトで有効であり、無効化できません ([Firefox バグ 1312328](https://bugzil.la/1312328))。
- 独自仕様である `-moz-context-properties` プロパティを実装しました ([Firefox バグ 1058040](https://bugzil.la/1058040))。
- 単位のない角度の値 `0` が、{{cssxref("gradient/linear-gradient")}} で正しく解釈されない問題を修正しました ([Firefox バグ 1363292](https://bugzil.la/1363292))。
- {{cssxref("::cue")}} 擬似要素に対応しました。これは、メディア要素内で提供するテキストキューに一致します ([Firefox バグ 1318542](https://bugzil.la/1318542))。

### SVG

- {{svgelement("radialGradient")}} の {{ SVGAttr("fr") }} 属性を実装しました ([Firefox バグ 1240275](https://bugzil.la/1240275))。

### JavaScript

- {{jsxref("SharedArrayBuffer")}} および {{jsxref("Atomics")}} オブジェクトをデフォルトで有効化しました。JavaScript の Shared Memory と Atomics の入門として、[A Taste of JavaScript's New Parallel Primitives](https://hacks.mozilla.org/2016/05/a-taste-of-javascripts-new-parallel-primitives/)<sup>(英語)</sup> をご覧ください。
- [オブジェクトの構造分解](/ja/docs/Web/JavaScript/Reference/Operators/Destructuring)で残余演算子 (`...`) に対応しました。また、スプレッド演算子 (`...`) が[オブジェクトリテラル](/ja/docs/Web/JavaScript/Reference/Operators/Spread_syntax#オブジェクトリテラルでのスプレッド構文)で動作するようになりました (Stage 3 ECMAScript proposal: [Object Rest/Spread Properties](https://github.com/tc39/proposal-object-rest-spread)<sup>(英語)</sup>。[Firefox バグ 1339395](https://bugzil.la/1339395))。
- [非同期ジェネレーターメソッド](/ja/docs/Web/JavaScript/Reference/Functions/Method_definitions#非同期ジェネレーターメソッド)に対応しました ([Firefox バグ 1353693](https://bugzil.la/1353693))。
- {{jsxref("String.prototype.toLocaleLowerCase()")}} および {{jsxref("String.prototype.toLocaleUpperCase()")}} メソッドで、ロケール固有の大文字・小文字の対応を言語タグで指定するための、省略可能な引数 `locale` に対応しました ([Firefox バグ 1318403](https://bugzil.la/1318403))。
- {{jsxref("Intl/Collator", "Intl.Collator")}} オブジェクトで `caseFirst` オプションに対応しました ([Firefox バグ 866473](https://bugzil.la/866473))。
- [Intl API](/ja/docs/Web/JavaScript/Reference/Global_Objects/Intl) でロケール設定が提供されていない場合に、オペレーティングシステムのデフォルトのロケールではなくブラウザーのデフォルトのロケールを使用するようになりました ([Firefox バグ 1346674](https://bugzil.la/1346674))。
- [テンプレートリテラル](/ja/docs/Web/JavaScript/Reference/Template_literals)の呼び出し地点オブジェクトが、生文字列のリストに基づいてレルムごとに正規化されるようになりました ([Firefox バグ 1108941](https://bugzil.la/1108941))。
- {{jsxref("TypedArray")}} のコンストラクター ({{jsxref("Int8Array")}}、{{jsxref("Float32Array")}} など) を ES2017 に更新しました。これらは `ToIndex` 操作を使用し、引数なしでコンストラクターを使用できるようになりました。この場合は、長さが 0 の型付き配列を返します ([Firefox バグ 1317383](https://bugzil.la/1317383))。

### API

#### 新規 API

- Firefox 53 から設定によって使用可能だった[バックグラウンドタスクの協調的スケジューリング API](/ja/docs/Web/API/Background_Tasks_API)（または単に**バックグラウンドタスク API**、`requestIdleCallback` API とも呼ばれる）を、デフォルトで有効化しました。この API を使用すると、ブラウザーが次の再描画の前に空き時間があると判断した場合に実行するタスクをスケジューリングできます。これにより、目に見えるパフォーマンスの低下を発生させずに、その空き時間をコードで使用できます ([Firefox バグ 1314959](https://bugzil.la/1314959))。
- [WebVR 1.1 API](/ja/docs/Web/API/WebVR_API) を、Windows でデフォルトで有効化しました (macOS は Nightly で使用できます)。この API により、ウェブアプリケーションからバーチャルリアリティ機器 (Oculus Rift や HTC Vive などのヘッドマウントディスプレイ) を使用できるようになります。制作者はディスプレイの位置や移動に関する情報を三次元シーン内の移動に変換し、そのディスプレイにコンテンツを表示できます。
- [交差オブザーバー API](/ja/docs/Web/API/Intersection_Observer_API)（祖先要素または文書の最上位の[ビューポート](/ja/docs/Glossary/Viewport)と対象要素との交差状態の変化を非同期に監視する手段）を追加しました ([Firefox バグ 1321865](https://bugzil.la/1321865))。

#### DOM

- {{domxref("Window")}} の {{domxref("Window.scrollX", "scrollX")}} および {{domxref("Window.scrollY", "scrollY")}} プロパティ (別名である {{domxref("Window.pageXOffset", "pageXOffset")}} および {{domxref("Window.pageYOffset", "pageYOffset")}} も同様) を、サブピクセル精度に更新しました。戻り値が整数ではなく、サブピクセル精度のディスプレイでスクロール位置をより正確に示す浮動小数点数値になります ([Firefox バグ 1151421](https://bugzil.la/1151421))。必要に応じて、整数に変換する {{jsxref("Math.round()")}} を使用できます。
- {{domxref("MediaQueryList")}} (および他の関連機能) を、最新の仕様に合わせて更新しました。[Firefox バグ 1354441](https://bugzil.la/1354441)、{{domxref("MediaQueryList")}}、{{domxref("MediaQueryListEvent")}} をご覧ください。
- リストの値を変更する {{domxref("DOMTokenList")}} のメソッドが、自動的にホワイトスペースをトリミングし、重複するトークンを削除するようになりました ([Firefox バグ 869788](https://bugzil.la/869788)。[ホワイトスペースのトリミングと重複トークンの削除](/ja/docs/Web/API/DOMTokenList#ホワイトスペースのトリミングと重複トークンの削除)もご覧ください)。
- 同等の HTML が生成された後に、JavaScript で {{domxref("HTMLInputElement")}} の `maxLength` プロパティを動的に変更できるようになりました ([Firefox バグ 1352799](https://bugzil.la/1352799))。
- {{domxref("URL.URL", "URL()")}} コンストラクターの base (第二引数) が `DOMString` を受け入れないようになりました。`USVString` のみ受け入れます。既存の {{domxref("URL")}} オブジェクトを base に使用することも可能であり、そのオブジェクトは自身を `href` 属性の文字列に変換します ([Firefox バグ 1368950](https://bugzil.la/1368950))。

#### DOM イベント

- {{domxref("Document.createEvent()")}} メソッドが対応するイベントの型を、最新の DOM 仕様に合わせて更新しました ([Firefox バグ 1251198](https://bugzil.la/1251198))。
- {{domxref("MessageEvent.origin")}} プロパティの値が、`DOMString` 型から `USVString` 型に替わりました。また、{{domxref("MessageEvent.source")}} プロパティが `MessageEventSource` 値 (これは {{glossary("WindowProxy")}}、{{domxref("MessagePort")}}、{{domxref("ServiceWorker")}} オブジェクトにできます) をとるようになりました ([Firefox バグ 1311324](https://bugzil.la/1311324))。
- ピンチズームのジェスチャーを、{{domxref("Element/wheel_event","wheel")}} イベントと `Ctrl` キーの組み合わせに対応付けました。モバイル画面やトラックパッドでピンチズームのジェスチャーを使用して、制作者が簡単なズーム機能を実装できるようにするため、この対応付けを実装しました (一般的に、マウスホイールと `Ctrl` キーでズームします) ([Firefox バグ 1052253](https://bugzil.la/1052253))。

#### 選択 API

- 選択範囲が内部で移動したときに編集ホストがフォーカスを得る方法が、他のブラウザーと一致するよう [Selection API](/ja/docs/Web/API/Selection) を更新しました ([Firefox バグ 1318312](https://bugzil.la/1318312))。詳しくは [Selection API](/ja/docs/Web/API/Selection_API) をご覧ください。
- 最近の仕様の変更に合致するよう、{{domxref("Selection")}} API を更新しました ([Firefox バグ 1359371](https://bugzil.la/1359371)):
  - {{domxref("Selection.collapse", "collapse()")}} および {{domxref("Selection.extend", "extend()")}} メソッドの `offset` 引数を省略可能にしました。
  - {{domxref("Selection.collapse", "collapse()")}} メソッドの `node` 引数を null にすることが可能になりました。
  - {{domxref("Selection.containsNode", "containsNode()")}} メソッドの `partialContainment` 引数が省略可能になりました。
  - {{domxref("Selection.deleteFromDocument", "deleteFromDocument()")}} メソッドを追加しました。

- ウェブ互換性のため、および WebKit/Blink と一致させるため、{{domxref("Selection")}} API で {{domxref("Selection.removeAllRanges()")}} および {{domxref("Selection.collapse()")}} の別名として、`Selection.empty()` および `Selection.setPosition()` を追加しました ([Firefox バグ 1359387](https://bugzil.la/1359387))。
- [Storage API](/ja/docs/Web/API/Storage_API) の {{domxref("StorageManager.persist()")}} および {{domxref("StorageManager.persisted()")}} メソッドを実装して、`Window` コンテキストに公開しました ([Firefox バグ 1286717](https://bugzil.la/1286717))。

#### ワーカー

- ワーカーおよび共有ワーカーを、識別用の `name` プロパティをつけて作成できるようになりました。{{domxref("Worker.Worker", "Worker()")}} および {{domxref("SharedWorker.SharedWorker", "SharedWorker()")}} コンストラクター、{{domxref("DedicatedWorkerGlobalScope")}} および {{domxref("SharedWorkerGlobalScope")}} インターフェイスをご覧ください ([Firefox バグ 1364297](https://bugzil.la/1364297))。
- {{domxref("Window.setTimeout()")}}、{{domxref("WorkerGlobalScope.setTimeout()")}}、{{domxref("Window.setInterval()")}}、{{domxref("WorkerGlobalScope.setInterval()")}} は、バックグラウンドのタブでトラッキングスクリプトに対して最小間隔でスロットルされるようになりました。[トラッキングスクリプトのタイムアウトを制限する](/ja/docs/Web/API/Window/setTimeout#トラッキングスクリプトのタイムアウトを制限する)をご覧ください ([Firefox バグ 1355311](https://bugzil.la/1355311))。

#### サービスワーカー/プッシュ通知

- サービスワーカーコンテキストに送信されたメッセージ (例えば、{{domxref("ServiceWorkerGlobalScope.message_event","onmessage")}} のイベントオブジェクトとして) は、他のウェブメッセージング機能との一貫性を保つため、{{domxref("MessageEvent")}} オブジェクトで表されるようになりました。
- {{domxref("PushManager.subscribe()")}} メソッドが `applicationServerKey` の値として、{{jsxref("ArrayBuffer")}} または Base64 エンコードされた文字列を受け入れるようになりました ([Firefox バグ 1337348](https://bugzil.la/1337348))。

#### ウェブオーディオ API

- {{domxref("AudioContext")}} インターフェイスの標準外コンストラクターは、コンテキストの用途を示す列挙型の文字列を受け入れるもので、`options` 引数が与えられるとエラーが発生していました。この標準外コンストラクターを削除しました。ただし、`options` 引数は Firefox ではまだ対応しておらず、現在は無視されることに注意してください ([Firefox バグ 1361475](https://bugzil.la/1361475))。

#### WebRTC

- ソース機器がステレオ音声を提供する場合に、{{domxref("mediaDevices.getUserMedia", "getUserMedia()")}} がデフォルトでステレオ音声ストリームを提供するようになりました。モノラル入力を明示的に要求する機能は [Firefox 56](/ja/docs/Mozilla/Firefox/Releases/56) で対応する予定です。現在、この機能はデスクトップでのみ動作します。モバイル版 Firefox はステレオ音声入力ソースに対応していません ([Firefox バグ 971528](https://bugzil.la/971528))。
- `getUserMedia()` の [メディア能力、制約、設定](/ja/docs/Web/API/Media_Capture_and_Streams_API/Constraints) である `autoGainControl` および `noiseSuppression` が仕様書に準拠しました。以前は `moz` 接頭辞がついていました ([Firefox バグ 1366415](https://bugzil.la/1366415))。
- 制約セットを空にして `getUserMedia()` を呼び出したとき、誤って `TypeError` はなく `NotSupportedError` を返していました。この問題を修正しました ([Firefox バグ 1349480](https://bugzil.la/1349480))。
- 以下の新しい WebRTC 統計値を使用できます。`framesEncoded`、`pliCount`、`nackCount`、`firCount` ([Firefox バグ 1348657](https://bugzil.la/1348657))。
- 以前は `mozRtt` と呼ばれていた `RTCInboundRTPStreamStats` 辞書のフィールドを、仕様書に合わせて `roundTripTime` に改名しました。また、標準仕様に準拠するよう `roundTripTime` の動作を調整しました。このフィールドは、RTCP Receiver Report の RTCP タイムスタンプに基づいて、秒単位でラウンドトリップタイムを推定する倍精度浮動小数点値です ({{RFC(3550, "", "6.4.1")}} で説明されているアルゴリズムに準拠します) ([Firefox バグ 1344970](https://bugzil.la/1344970))。ただし、このプロパティはまもなく別の辞書 (`RTCRemoteInboundRTPStreamStats`) に移動する予定であることに注意してください ([Firefox バグ 1380555](https://bugzil.la/1380555))。
- `RTCRTPStreamStats` 辞書が、`firCount`、`pliCount`、`nackCount` フィールドを持つようになりました。これは、接続の信頼性を判断するために使用できる低レベルの情報を返します ([Firefox バグ 1348657](https://bugzil.la/1348657))。
- `RTCOutboundRTPStreamStats` 辞書が `framesEncoded` フィールドを持つようになりました。これは、ストリーム用のエンコードが成功したフレームの数を報告します。この情報を使用して、フレームレートを計算できます ([Firefox バグ 1348657](https://bugzil.la/1348657))。
- Android でビデオ通話のパフォーマンス向上とバッテリー節約のため、ハードウェアによる動画エンコードを有効化する[設定](https://bugzil.la/1265755#c36)<sup>(英語)</sup>を追加しました。これは [Firefox 56](/ja/docs/Mozilla/Firefox/Releases/56) でデフォルトで有効化します ([Firefox バグ 1265755](https://bugzil.la/1265755))。

#### Encrypted Media Extensions API

- 現在の Firefox は、仕様書で認められていないにもかかわらず、保護されていないコンテキストで Encrypted Media Extensions を使用できます。近い将来にこの動作は変更され、Firefox 55 以降、保護されていないコンテキストで使用すると、[ウェブコンソール](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html)<sup>(英語)</sup> に非推奨である旨の警告が出力されます ([Firefox バグ 1361000](https://bugzil.la/1361000))。
- 現在の Firefox は、仕様書で必須となっているにもかかわらず、少なくとも 1 つの `MediaKeySystemCapabilities` オブジェクトを `suggestedConfigurations` 引数に含めて {{domxref("Navigator.requestMediaKeySystemAccess()")}} に渡すことを要求していません。Firefox 55 以降、対応するコーデックを指定せずに音声または動画の構成を指定すると、ウェブコンソールに警告が出力されます。まもなく、音声と動画のうち一方以上の有効な構成を含めない場合、例外が発生するようになります ([Firefox バグ 1368683](https://bugzil.la/1368683))。

#### WebGL

- {{domxref("WEBGL_compressed_texture_s3tc_srgb")}} 拡張が、[WebGL](/ja/docs/Web/API/WebGL_API) および [WebGL2](/ja/docs/Web/API/WebGL2RenderingContext) コンテキストで使用可能になりました ([Firefox バグ 1325113](https://bugzil.la/1325113))。

### セキュリティ

- [位置情報 API](/ja/docs/Web/API/Geolocation_API) が、[保護されたコンテキスト](/ja/docs/Web/Security/Defenses/Secure_Contexts) である場合に限り利用可能になりました ([Firefox バグ 1072859](https://bugzil.la/1072859))。
- [ストレージ API](/ja/docs/Web/API/Storage_API) が、[保護されたコンテキスト](/ja/docs/Web/Security/Defenses/Secure_Contexts) である場合に限り利用可能になりました ([Firefox バグ 1268804](https://bugzil.la/1268804))。
- localhost で、混在コンテンツの読み込みを許可しました ([Firefox バグ 903966](https://bugzil.la/903966))。
- リモートの JAR ファイルの読み込みを再び無効化しました ([Firefox バグ 1329336](https://bugzil.la/1329336))。

### プラグイン

- Flash コンテンツが「クリックで有効化」になるようになりました ([Firefox バグ 1317856](https://bugzil.la/1317856))。これはすべての Nightly ユーザーとベータ版ユーザーの 50% に直ちに適用しました。Firefox 55 リリース版では、リリース後 2 週間でユーザーの 5%、4 週間で 25%、6 週間で 100% に適用する予定です ([Firefox バグ 1365714](https://bugzil.la/1365714))。
- Flash および他のプラグインは、`http://` および `https://` 以外の URL スキームで読み込むことができなくなりました ([Firefox バグ 1335475](https://bugzil.la/1335475))。

### その他

- Linux 版 Firefox が、`-headless` フラグを使用してヘッドレスモードで実行できるようになりました ([Firefox バグ 1356681](https://bugzil.la/1356681))。

## ウェブプラットフォームから廃止

### HTML

- `xml:base` 属性を、[`style`](/ja/docs/Web/HTML/Reference/Global_attributes/style) 属性内に現れるパスのベース URL として使用できなくなりました。例えば、
  `<div xml:base="https://example.com/" style="background:url(picture.jpg)"></div>` のような使用方法です ([Firefox バグ 1350521](https://bugzil.la/1350521))。
- Firefox 55 以降、他のブラウザーが対応していないため、コンテンツ文書における {{htmlelement("style")}} 要素の `scoped` 属性が設定項目 (`layout.css.scoped-style.enabled`) の背後に隠されました。
- {{htmlelement("meta")}} 要素の [`http-equiv`](/ja/docs/Web/HTML/Reference/Elements/meta#http-equiv) 属性における、あまり知られていない値である `MSThemeCompatible` の対応を Firefox から削除しました。他の現行ブラウザーは対応せず、互換性の問題を発生させていました ([Firefox バグ 966240](https://bugzil.la/966240))。

### CSS

- 独自仕様である `:-moz-bound-element` 擬似クラスを削除しました ([Firefox バグ 1350147](https://bugzil.la/1350147))。
- {{cssxref("text-decoration-line")}} の独自仕様の値である `-moz-anchor-decoration` を削除しました ([Firefox バグ 1355734](https://bugzil.la/1355734))。

### API

- `UIEvent.isChar` プロパティは Firefox 以外のブラウザーで対応されておらず、macOS 以外では完全には実装されていませんでした。このため、他のブラウザーに合わせるため Firefox 55 で削除しました。
- Firefox OS 固有の Device Storage API を、プラットフォームから削除しました ([Firefox バグ 1299500](https://bugzil.la/1299500))。
- 標準外の {{domxref("Window.find()")}} メソッドの `aShowDialog` 引数 (ブラウザーで「検索」ダイアログを開くかどうか指定できます) を削除しました ([Firefox バグ 1348409](https://bugzil.la/1348409))。
- `HTMLFormElement.requestAutoComplete()` メソッドを削除しました ({{domxref("HTMLFormElement")}} を参照) ([Firefox バグ 1270740](https://bugzil.la/1270740))。
- 標準外で Mozilla 固有の WebRTC オプションである `mozDontOfferDataChannel` および `mozBundleOnly` を、`RTCOfferOptions` 辞書から削除しました。また、これらは {{domxref("RTCPeerConnection.createOffer()")}} で対応しません ([Firefox バグ 1196974](https://bugzil.la/1196974))。
- Firefox OS 固有の `Audio Channels API` を、{{domxref("HTMLMediaElement")}} および {{domxref("AudioContext")}} から削除しました ([Firefox バグ 1358061](https://bugzil.la/1358061))。

### SVG

- `SVGZoomEvent` および `SVGZoomEvents` インターフェイスを、`<svg>` の `onzoom` 属性とともに SVG2 仕様および Gecko から削除しました ([Firefox バグ 1314388](https://bugzil.la/1314388))。

## アドオン開発者と Mozilla 開発者向けの変更点

### WebExtensions

- [`contextMenus.create()` の `command` プロパティにより、コンテキストメニューからブラウザーアクションポップアップ、ページアクションポップアップ、サイドバーを開けるようになりました。](/ja/docs/Mozilla/Add-ons/WebExtensions/API/menus/create)
- [proxy API](/ja/docs/Mozilla/Add-ons/WebExtensions/API/proxy)
- [`chrome_settings_overrides` キーにより、ブラウザーのホームページを上書きできるようになりました。](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/chrome_settings_overrides)
- `browser_style` プロパティにより、[ブラウザーアクションポップアップ](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_action)、[サイドバー](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/sidebar_action)、[オプションページ](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/options_ui) にブラウザーライクなスタイルを適用できます。
- [permissions API](/ja/docs/Mozilla/Add-ons/WebExtensions/API/permissions)
