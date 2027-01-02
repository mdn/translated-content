---
title: Firefox 39 開発者向けリリースノート
short-title: Firefox 39
slug: Mozilla/Firefox/Releases/39
l10n:
  sourceCommit: 56f3d7018159127dbe92842413fb45d0aa7e8193
---

Firefox 39 は、2015 年 7 月 2 日にリリースされました。この記事では、ウェブ開発者だけでなく、Firefox および Gecko 開発者、アドオン開発者に役立つ主な変更点をまとめています。

## ウェブ開発者向けの変更点一覧

### 開発者ツール

ハイライト:

- _WebIDE_ で Wi-Fi 経由で Firefox OS 端末をデバッグできるようになりました。
- _WebIDE_ で Cordova プロジェクトに対応しました。
- [アニメーションビュー: 巻き戻し、早送り、特定の時間へのジャンプ](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/work_with_animations/index.html#firefox-39)<sup>(英語)</sup>
- [三次ベジェ曲線エディターに 31 個のプリセットを追加](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/work_with_animations/index.html#firefox-39)<sup>(英語)</sup>
- [ページインスペクターで要素のドラッグ・アンド・ドロップに対応](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_html/index.html#drag-and-drop)<sup>(英語)</sup>
- [ウェブコンソールのコマンド履歴がセッションをまたいで維持されるようになりました](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html#command-history)<sup>(英語)</sup>
- [$\_ コンソールコマンドで最後に評価された結果を表示](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html#helper-commands)<sup>(英語)</sup>
- [インライン要素のボックスモデルハイライトを改善](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_the_box_model/index.html#firefox-39)<sup>(英語)</sup>

[Firefox 38 から Firefox 39 の間に解決した開発ツール関連のバグ一覧](https://bugzilla.mozilla.org/buglist.cgi?resolution=FIXED&classification=Client%20Software&query_based_on=devtools_resolved_week&chfieldto=2015-03-31&chfield=resolution&query_format=advanced&chfieldfrom=2015-02-22&chfieldvalue=FIXED&bug_status=RESOLVED&bug_status=VERIFIED&bug_status=CLOSED&component=Developer%20Tools&component=Developer%20Tools%3A%203D%20View&component=Developer%20Tools%3A%20Canvas%20Debugger&component=Developer%20Tools%3A%20Console&component=Developer%20Tools%3A%20Debugger&component=Developer%20Tools%3A%20Framework&component=Developer%20Tools%3A%20Graphic%20Commandline%20and%20Toolbar&component=Developer%20Tools%3A%20Inspector&component=Developer%20Tools%3A%20Memory&component=Developer%20Tools%3A%20Netmonitor&component=Developer%20Tools%3A%20Object%20Inspector&component=Developer%20Tools%3A%20Performance%20Tools%20%28Profiler%2FTimeline%29&component=Developer%20Tools%3A%20Responsive%20Mode&component=Developer%20Tools%3A%20Scratchpad&component=Developer%20Tools%3A%20Source%20Editor&component=Developer%20Tools%3A%20Storage%20Inspector&component=Developer%20Tools%3A%20Style%20Editor&component=Developer%20Tools%3A%20User%20Stories&component=Developer%20Tools%3A%20Web%20Audio%20Editor&component=Developer%20Tools%3A%20WebGL%20Shader%20Editor&component=Developer%20Tools%3A%20WebIDE&product=Firefox&known_name=devtools_resolved_week&list_id=12157026).

### CSS

- {{cssxref("list-style-type")}} と一括指定プロパティである {{cssxref("list-style")}} で、{{cssxref("&lt;string&gt;")}} 型に対応しました ([Firefox バグ 1144607](https://bugzil.la/1144607))。
- CSS スクロールスナップを実装しました ([Firefox バグ 945584](https://bugzil.la/945584)、[Firefox バグ 1138658](https://bugzil.la/1138658))。
- 最新の仕様に合致させるため、CSS アニメーションと CSS トランジションのカスケードを変更しました ([Firefox バグ 1125455](https://bugzil.la/1125455))。
- Nightly および Developer Edition では {{cssxref("writing-mode")}} による縦書きをデフォルトで有効にしましたが、Firefox Beta および Firefox Release では無効です ([Firefox バグ 1099032](https://bugzil.la/1099032))。実装はまだ完全ではなく、表など一部のウィジェットではすべての値に従いません。
- CSS の {{cssxref("filter")}} が `position: relative` と `overflow: hidden` の組み合わせのように動作するようになりました ([Firefox バグ 1125767](https://bugzil.la/1125767))。

### HTML

- 新しい {{glossary("ARIA")}} ロールである `switch` に対応しました ([Firefox バグ 1136563](https://bugzil.la/1136563))。
- 情報を開示することなく将来の接続を予約できる `<link rel="preconnect">` に対応しました ([Firefox バグ 1135160](https://bugzil.la/1135160))。

### JavaScript

- 第一引数が `RegExp` で第二引数に `flags` が指定された場合、[`RegExp` コンストラクター](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp)が例外を発生させないようになりました ([Firefox バグ 1108949](https://bugzil.la/1108949))。
- `Object.prototype.__noSuchMethod__` プロパティを非推奨にし、コンソール警告を発生させるようになりました ([Firefox バグ 1140428](https://bugzil.la/1140428)、[プラットフォームの告知](https://groups.google.com/forum/#!topic/mozilla.dev.platform/0EkHgphxUo8)も参照)。
- {{jsxref("Proxy")}} オブジェクトの実装を ES2015 仕様にさらに準拠させました。
  - {{jsxref("Global_Objects/Proxy/Proxy/defineProperty", "defineProperty")}} ハンドラーと {{jsxref("Global_Objects/Proxy/Proxy/set", "set")}} ハンドラーは、成功した場合に明示的に `true` を返す必要があり、厳格モードで失敗すると {{jsxref("TypeError")}} 例外を発生させるようになりました ([Firefox バグ 1132522](https://bugzil.la/1132522))。
  - {{domxref("window")}} オブジェクトをターゲットに設定した場合、これらのハンドラーは `TypeError` を発生させるようになりました ([Firefox バグ 828137](https://bugzil.la/828137))。

- [アロー関数](/ja/docs/Web/JavaScript/Reference/Functions/Arrow_functions) (`=>`) を使用するとき、アロー関数の引数の後に行末文字 (`\n`) を置けなくなりました (`() \n => {}`) ([Firefox バグ 1141392](https://bugzil.la/1141392))。
- {{jsxref("RegExp.prototype.toString")}} をジェネリック関数にしました ([Firefox バグ 1079919](https://bugzil.la/1079919))。
- {{jsxref("String.prototype.match()")}}、{{jsxref("String.prototype.search()")}}、{{jsxref("String.prototype.replace()")}} の標準外の `flags` 引数を非推奨にし、コンソール警告を発生させるようになりました ([Firefox バグ 1142351](https://bugzil.la/1142351))。
- 最新の ES2015 ドラフトに準拠させるため、{{jsxref("Object.assign()")}} の try/catch の動作を削除しました ([Firefox バグ 1103344](https://bugzil.la/1103344))。

### インターフェイス/API/DOM

- 実験的な `CanvasRenderingContext2D.addHitRegion()` メソッドが `path` オプションに対応しました。これにより、ヒット領域を {{domxref("Path2D")}} オブジェクトに追加できます ([Firefox バグ 1129147](https://bugzil.la/1129147))。
- {{domxref("FormData")}} オブジェクトを操作する新しいメソッドを追加しました ([Firefox バグ 1085283](https://bugzil.la/1085283))。また、ウェブワーカーで `FormData` に対応しました ([Firefox バグ 739173](https://bugzil.la/739173))。
- 標準外の `XMLHttpRequest.sendAsBinary()` メソッドを削除しました。代わりの方法は、[バイナリーデータの送受信](/ja/docs/Web/API/XMLHttpRequest_API/Sending_and_Receiving_Binary_Data)の説明を参照してください ([Firefox バグ 853162](https://bugzil.la/853162))。
- ウェブアニメーションの実験的な実装を進展させ、{{domxref("Animation/startTime", "AnimationPlayer.startTime")}} を書き込み可能にしました ([Firefox バグ 1073379](https://bugzil.la/1073379))。
- [サービスワーカー](/ja/docs/Web/API/Service_Worker_API)の実験的な実装を進展させ、{{domxref("Cache")}} インターフェイスと {{domxref("CacheStorage")}} インターフェイスを実装しました ([Firefox バグ 940273](https://bugzil.la/940273))。
- 実験的な [Fetch API](/ja/docs/Web/API/Fetch_API) をデフォルトで有効にしました ([Firefox バグ 1133861](https://bugzil.la/1133861))。
- WebGL2 の実験的な実装を進展させ、{{domxref("WebGLSync")}} を実装しました ([Firefox バグ 1048721](https://bugzil.la/1048721))。
- デスクトップ版では、{{domxref("MouseEvent.offsetX")}} と {{domxref("MouseEvent.offsetY")}} に対応しました ([Firefox バグ 69787](https://bugzil.la/69787))。Android 版 Firefox と Firefox OS では対応していません ([Firefox 43](/ja/docs/Mozilla/Firefox/Releases/43)で対応予定)。

### MathML

_変更なし。_

### SVG

_変更なし。_

### Audio/Video

_変更なし。_

### その他

- [WOFF2](/ja/docs/Web/CSS/Guides/Fonts/WOFF) フォントに対応し、Firefox のリリース版でデフォルトで有効にしました (Nightly と Developer Edition に加え、Beta と Release でも有効) ([Firefox バグ 1084026](https://bugzil.la/1084026))。
- [`-remote`](https://wiki.mozilla.org/Firefox/CommandLineOptions#-remote_remote_command) コマンドラインオプションを削除しました ([Firefox バグ 1080319](https://bugzil.la/1080319))。
- 新しい [Unicode 8.0 肌色絵文字](https://www.bbc.co.uk/news/newsbeat-32220611)に対応しました ([Firefox バグ 1153460](https://bugzil.la/1153460))。

## ネットワーク

- SSLv3 に完全に対応しなくなりました ([Firefox バグ 1106470](https://bugzil.la/1106470))。

## セキュリティ

_変更なし。_

## アドオン開発者と Mozilla 開発者向けの変更点

_変更なし。_
