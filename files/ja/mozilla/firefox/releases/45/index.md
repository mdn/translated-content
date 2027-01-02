---
title: Firefox 45 開発者向けリリースノート
short-title: Firefox 45
slug: Mozilla/Firefox/Releases/45
l10n:
  sourceCommit: f0179562ad8e2a4dd1f0916c529792198d7e06b2
---

Firefox Developer Edition をインストールすると、Firefox の最新の開発者向け機能を試せます。Firefox 45 は、2016 年 3 月 8 日にリリースされました。この記事では、ウェブ開発者だけでなく、Firefox および Gecko 開発者、アドオン開発者に役立つ主な変更点をまとめています。

## ウェブ開発者向けの変更点一覧

### 開発者ツール

ハイライト:

- [ページインスペクターで全文検索](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_html/index.html#searching)<sup>(英語)</sup>
- [メモリーツールでヒープスナップショットの差分を表示](https://firefox-source-docs.mozilla.org/devtools-user/memory/basic_operations/index.html#comparing-snapshots)<sup>(英語)</sup>
- [ネットワークモニターに `DOMContentLoaded` イベントと `load` イベントを表示](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html#timeline)<sup>(英語)</sup>
- [アニメーションインスペクターの改良](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/work_with_animations/index.html)<sup>(英語)</sup>

[Firefox 43 と Firefox 44 の間に解決した開発ツール関連のバグ一覧](https://bugzilla.mozilla.org/buglist.cgi?bug_status=RESOLVED&bug_status=VERIFIED&chfield=resolution&chfieldfrom=2015-10-29&chfieldto=2015-12-14&chfieldvalue=FIXED&classification=Client%20Software&component=Developer%20Tools&component=Developer%20Tools%3A%203D%20View&component=Developer%20Tools%3A%20about%3Adebugging&component=Developer%20Tools%3A%20Animation%20Inspector&component=Developer%20Tools%3A%20Canvas%20Debugger&component=Developer%20Tools%3A%20Computed%20Styles%20Inspector&component=Developer%20Tools%3A%20Console&component=Developer%20Tools%3A%20CSS%20Rules%20Inspector&component=Developer%20Tools%3A%20Debugger&component=Developer%20Tools%3A%20Font%20Inspector&component=Developer%20Tools%3A%20Framework&component=Developer%20Tools%3A%20Graphic%20Commandline%20and%20Toolbar&component=Developer%20Tools%3A%20Inspector&component=Developer%20Tools%3A%20JSON%20Viewer&component=Developer%20Tools%3A%20Memory&component=Developer%20Tools%3A%20Netmonitor&component=Developer%20Tools%3A%20Object%20Inspector&component=Developer%20Tools%3A%20Performance%20Tools%20%28Profiler%2FTimeline%29&component=Developer%20Tools%3A%20Responsive%20Mode&component=Developer%20Tools%3A%20Scratchpad&component=Developer%20Tools%3A%20Source%20Editor&component=Developer%20Tools%3A%20Storage%20Inspector&component=Developer%20Tools%3A%20Style%20Editor&component=Developer%20Tools%3A%20User%20Stories&component=Developer%20Tools%3A%20Web%20Audio%20Editor&component=Developer%20Tools%3A%20WebGL%20Shader%20Editor&component=Developer%20Tools%3A%20WebIDE&product=Firefox&resolution=FIXED&list_id=12753878).

### HTML

- コンテンツセキュリティポリシーを {{HTMLElement("meta")}} 要素で直接設定できるようになりました ([Firefox バグ 663570](https://bugzil.la/663570))。
- {{HTMLElement("img")}}、{{HTMLElement("area")}}、{{HTMLElement("a")}}、{{HTMLElement("iframe")}} の `referrer` 属性を `referrerpolicy` に改名しました ([Firefox バグ 1187357](https://bugzil.la/1187357))。
- ビューポートの変更やリサイズによって、`<img srcset>` のレスポンシブ画像が再選択されるようになりました ([Firefox バグ 1166138](https://bugzil.la/1166138))。

### CSS

- {{cssxref("word-spacing")}} がパーセント値に対応しました ([Firefox バグ 1038663](https://bugzil.la/1038663))。
- CSS グリッドの実装を改善し、実験的な状態ではなくしました。Nightly および Developer Edition ではデフォルトで有効になりましたが、Beta および Release では無効です ([Firefox バグ 1000592](https://bugzil.la/1000592)):
  - 隙間、つまり `grid-column-gap`、`grid-row-gap`、`grid-gap` プロパティに対応しました ([Firefox バグ 1176792](https://bugzil.la/1176792))。
  - グリッドアイテムの暗黙の最小サイズ、つまり {{cssxref("min-width")}} および {{cssxref("min-height")}} の `auto` の特殊な動作を実装しました ([Firefox バグ 1176775](https://bugzil.la/1176775))。
  - グリッドレイアウトで {{cssxref("align-self")}} および {{cssxref("justify-self")}} に対応しました ([Firefox バグ 1151213](https://bugzil.la/1151213))。
  - グリッドレイアウトで {{cssxref("align-content")}} および {{cssxref("justify-content")}} に対応しました ([Firefox バグ 1151214](https://bugzil.la/1151214))。
  - `grid-template-columns` と `grid-template-rows` の解決値をピクセル単位にしました ([Firefox バグ 978212](https://bugzil.la/978212))。
  - 関連機能である `display: contents` は [Firefox 37](/ja/docs/Mozilla/Firefox/Releases/37) から対応しています。

- CSS グリッドの CSS ボックス配置に完全対応しました。不足していた `start`、`end`、`self-start`、`self-end`、`left`、`right`、`last-baseline`、`space-evenly` の値に対応しました ([Firefox バグ 1176782](https://bugzil.la/1176782))。CSS ボックス配置は現在、CSS フレックスボックスと CSS グリッドにのみ適用されます。
- CSS グリッドと CSS フレックスボックスの両方で、`<fieldset>` のレイアウトに対応しました ([Firefox バグ 1230207](https://bugzil.la/1230207))。
- {{cssxref("float")}} および {{cssxref("clear")}} に値 `inline-start` および `inline-end` を追加しました ([Firefox バグ 1122918](https://bugzil.la/1122918))。Nightly、Aurora (Developer Edition)、Firefox OS ではデフォルトで有効です。Release または Beta で有効化するには、設定項目 `layout.css.float-logical-values.enabled` を `true` に変更してください。
- {{cssxref("text-emphasis")}}、{{cssxref("text-emphasis-style")}}、{{cssxref("text-emphasis-color")}}、{{cssxref("text-emphasis-position")}} を実装しました。デフォルトでは無効です (`layout.css.text-emphasis.enabled` を `true` に設定すると有効化できます) ([Firefox バグ 1040668](https://bugzil.la/1040668))。
- ウェブ互換性のため、いくつかの `-webkit` 接頭辞付きプロパティおよび値を設定項目 `layout.css.prefixes.webkit` の後で使用できるようにしました。デフォルトは `false`です。
  - ウェブ互換性のため、`-webkit-backface-visibility`、`-webkit-perspective`、`-webkit-perspective-origin` を追加しました。設定項目 `layout.css.prefixes.webkit` の後で利用でき、デフォルトは `false`です ([Firefox バグ 1179444](https://bugzil.la/1179444))。

### JavaScript

- ES2015 の[クラス](/ja/docs/Web/JavaScript/Reference/Classes)をデフォルトで有効にしました ([Firefox バグ 1197932](https://bugzil.la/1197932))。
- [式クロージャー](/ja/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features#statements_2)を非推奨にし、コンソール警告を表示するようになりました ([Firefox バグ 995610](https://bugzil.la/995610))。
- 関数引数を実行した後、{{jsxref("String.prototype.replace")}} が {{jsxref("Global_Objects/RegExp/n", "RegExp の静的プロパティ", "", 1)}}を復元しないようになりました ([Firefox バグ 1226936](https://bugzil.la/1226936))。
- {{jsxref("Math.random()")}} を XorShift128+ アルゴリズムに更新しました ([Firefox バグ 322529](https://bugzil.la/322529))。

### インターフェイス/API/DOM

#### DOM および HTML DOM

- 互換性のため、標準外の [`Node.innerText`](/ja/docs/Web/API/HTMLElement/innerText) プロパティを実装しました ([Firefox バグ 264412](https://bugzil.la/264412))。
- {{domxref("HTMLImageElement.srcset")}} 属性がリサイズやビューポートの変更に反応するようになりました ([Firefox バグ 1166138](https://bugzil.la/1166138))。
- {{domxref("Element.getAttributeNames()")}} を実装しました ([Firefox バグ 1228634](https://bugzil.la/1228634))。

#### WebGL

WebGL 2 の実装を拡張しました。

- プログラムとシェーダーへの対応を追加しました ([Firefox バグ 1048743](https://bugzil.la/1048743))。
- ユニフォームと属性への対応を追加しました ([Firefox バグ 1048745](https://bugzil.la/1048745))。
- フレームバッファーオブジェクトを実装しました ([Firefox バグ 1048732](https://bugzil.la/1048732))。
- レンダーバッファーオブジェクトを実装しました ([Firefox バグ 1048733](https://bugzil.la/1048733))。

#### IndexedDB

_変更なし。_

#### サービスワーカー

- {{domxref("Clients.get()")}} および {{domxref("FetchEvent.clientId")}} を実装しました ([Firefox バグ 1222464](https://bugzil.la/1222464))。
- {{domxref("Clients.openWindow()")}} を実装しました ([Firefox バグ 1172870](https://bugzil.la/1172870))。
- {{domxref("Clients.matchAll()")}} を呼び出す際に引数として渡せるオプションオブジェクトに、`includeUncontrolled` プロパティを含められるようになりました。これは論理値です。`true` を設定すると、照合操作は現在のサービスワーカーと同じオリジンを共有するすべてのサービスワーカークライアントを返します。それ以外の場合は、現在のサービスワーカーによって制御されるサービスワーカークライアントのみを返します。デフォルトは `false`です。

#### WebRTC

_変更なし。_

#### 新しい API

_変更なし。_

#### その他

- デスクトップ版 Firefox で[ウェブ音声合成 API](/ja/docs/Web/API/Web_Speech_API)を実装しました ([Firefox バグ 1003439](https://bugzil.la/1003439))。
- {{domxref("Window/storage_event", "storage")}} イベントを追加しました。
- ウェブアニメーション API の実験的な実装に `ComputedTiming` インターフェイスを追加しました ([Firefox バグ 1108055](https://bugzil.la/1108055))。
- {{domxref("Document.selectionchange_event", "Document.onselectionchange")}} イベントハンドラーのプロパティを追加しました ([Firefox バグ 1231193](https://bugzil.la/1231193))。
- {{domxref("MediaStream.removeTrack()")}} を呼び出してメディアストリームから動画トラックを削除した後、{{domxref("MediaStream.addTrack()")}} を使用して別の動画トラックを追加し、再生できるようになりました ([Firefox バグ 1223696](https://bugzil.la/1223696))。

### MathML

_変更なし。_

### SVG

- Moz2D のバックエンドが cairo の場合、SVG のストロークヒットテストに問題がある状態を修正しました ([Firefox バグ 676001](https://bugzil.la/676001))。
- 変形または平行移動の値が大きい要素を操作できない問題を修正しました ([Firefox バグ 1217012](https://bugzil.la/1217012))。

### Audio/Video

- 修正: 再生時間の丸め誤差により、Firefox 41以降で音声再生が途切れる問題 ([Firefox バグ 1222866](https://bugzil.la/1222866))。

## HTTP

- ウェブコンテンツからアクセスした場合、`jar:` プロトコルをデフォルトで無効にしました。必要に応じて設定項目 `network.jar.block-remote-files` を `false` に変更すると有効化できます ([Firefox バグ 1215235](https://bugzil.la/1215235))。

## セキュリティ

- {{HTTPHeader("Content-Security-Policy")}} を {{HTMLElement("meta")}} 要素で指定できるようになりました ([Firefox バグ 663570](https://bugzil.la/663570))。
- CSP のポリシーディレクティブ {{CSP("child-src")}} に対応しました ([Firefox バグ 1045891](https://bugzil.la/1045891))。
- 有効期間が 27か月を超える EV 証明書を DV 証明書として扱うようになりました ([Firefox バグ 1222903](https://bugzil.la/1222903))。

## アドオン開発者と Mozilla 開発者向けの変更点

### インターフェイス

_変更なし。_

### XUL

- タブグループを[削除しました](https://support.mozilla.org/kb/tab-groups-removal)。

### JavaScript コードモジュール

_変更なし。_

### XPCOM

_変更なし。_

### 検索プラグイン

Firefox 45以降、ユーザープロファイルの `searchplugins` ディレクトリーにある検索プラグインは、起動時に自動的に読み込まれなくなりました。代わりに、ユーザーがインストールしたプラグインの一覧を維持し、その一覧にあるプラグインのみを読み込みます。つまり、新しい検索プラグインをインストールする方法は、Firefox の UI でユーザー自身がインストールする方法 ([OpenSearch 検出](/ja/docs/Web/XML/Guides/OpenSearch)など) またはアドオンによるインストールに限られます。また、新しい検索プラグインをインストールしたとき、将来プロファイルのデバッグやクリーニングツールで使用できるよう、インストール元に関する追加情報を記録します。

### その他

- chrome コンテキストでは、WebIDL コンストラクターを [`new`](/ja/docs/Web/JavaScript/Reference/Operators/new) 演算子なしで呼び出せました。Firefox 30以降、ウェブコンテンツと同様に、このようなコードを chrome コンテキストでも [`TypeError`](/ja/docs/Web/JavaScript/Reference/Global_Objects/TypeError)が発生させるようになりました。例えば、`var req = XMLHttpRequest();` は `var req = new XMLHttpRequest();` にする必要があります。
