---
title: Firefox 30 開発者向けリリースノート
short-title: Firefox 30
slug: Mozilla/Firefox/Releases/30
l10n:
  sourceCommit: 56f3d7018159127dbe92842413fb45d0aa7e8193
---

Firefox 30 は米国時間 [2014 年 6 月 10 日](https://whattrainisitnow.com/release/?version=30)にリリースされました。この記事では、ウェブ開発者だけでなく Firefox や Gecko の開発者、アドオン開発者にも役立つ主な変更点を掲載しています。

## ウェブ開発者向けの変更点一覧

### 開発者ツール

- ボックスモデルのハイライト表示機能を実装しました ([Firefox バグ 663778](https://bugzil.la/663778))。
- コンソールの出力に DOM ノードがあるとき、その出力にマウスポインターを載せるとノードをハイライト表示します ([Firefox バグ 757866](https://bugzil.la/757866))。同様に、すべての JS 関数やオブジェクトをコンソールの出力でハイライトします ([Firefox バグ 584733](https://bugzil.la/584733))。コンソールの改善点について、詳しくは[こちらのブログ投稿](https://web.archive.org/web/20150427210606/http://mihai.sucan.ro/mihai/blog/web-console-improvements-episode-30)をご覧ください。
- {{domxref("console/count_static", "console.count()")}} をサポートしました ([Firefox バグ 922208](https://bugzil.la/922208))。

### CSS

- {{cssxref("background-blend-mode")}} プロパティをデフォルトで有効にしました ([Firefox バグ 970600](https://bugzil.la/970600))。
- 標準外である `overflow-clip-box` プロパティを、UI スタイルシートでの使用に限り実装しました ([Firefox バグ 966992](https://bugzil.la/966992))。
- {{cssxref("line-height")}} プロパティが単一行のテキスト入力 (`<input type=text|password|email|search|tel|url|unknown>`) に作用します。ただし `1.0` を下回る line-height に縮小することはできません ([Firefox バグ 349259](https://bugzil.la/349259))。
- {{cssxref("line-height")}} プロパティは `type=button` にも、制限なく作用します ([Firefox バグ 697451](https://bugzil.la/697451))。
- キーフレームの名前を変更しても既存の要素に反映されない問題を修正しました ([Firefox バグ 978648](https://bugzil.la/978648))。
- 内部の位置指定された表要素を含むブロックについて、配置が相対配置ではなく絶対配置にならない問題を修正しました ([Firefox バグ 63895](https://bugzil.la/63895))。

### HTML

_変更なし。_

### JavaScript

- ES2015 互換の新たな[配列内包](/ja/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features) `[for (item of iterable) item]` および [Generator 内包](/ja/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features) `(for (item of iterable) item)` を実装しました ([Firefox バグ 979865](https://bugzil.la/979865))。
- [型付き配列](/ja/docs/Web/JavaScript/Reference/Global_Objects/TypedArray#プロパティへのアクセス)が拡張可能になり、新たな名前のプロパティをサポートしました ([Firefox バグ 695438](https://bugzil.la/695438))。
- {{jsxref("Error.prototype.stack")}} プロパティがカラム番号を含むようになり ([Firefox バグ 762556](https://bugzil.la/762556))、[`Function()` や `eval()` を呼び出す](/ja/docs/Web/JavaScript/Reference/Global_Objects/Error/stack#解説)際の動作が向上しました。ミニファイされた、あるいは生成された JavaScript コードのデバッグを改善する助けになります。
- `Promise.cast()` メソッドを {{jsxref("Promise.resolve()")}} に改名しました ([Firefox バグ 966348](https://bugzil.la/966348))。

### インターフェイス/API/DOM

- テレメトリーの収集を容易にする {{domxref("Navigator.sendBeacon")}} を実装しました ([Firefox バグ 936340](https://bugzil.la/936340))。
- {{domxref("HTMLLinkElement")}}、{{domxref("HTMLAreaElement")}}、{{domxref("HTMLAnchorElement")}} に、{{domxref("DOMTokenList")}} を返す `relList` プロパティを追加しました ([Firefox バグ 968637](https://bugzil.la/968637))。
- 最新の仕様により、{{domxref("AudioScheduledSourceNode.start")}} および {{domxref("AudioScheduledSourceNode.stop")}} の第一引数は省略可能かつデフォルト値が `0` になりました ([Firefox バグ 982541](https://bugzil.la/982541))。
- `Navigator.requestWakeLock()` メソッドおよび標準外の `MozWakeLock` メソッドは、デスクトップ版 Firefox でウェブから使用できなくなりました ([Firefox バグ 963366](https://bugzil.la/963366))。
- `DOM_VK_ENTER` 定数を {{domxref("KeyboardEvent")}} から削除しました ([Firefox バグ 969247](https://bugzil.la/969247))。
- ウェブコンポーネントの `Document.register()` を、最新版の仕様で説明されている動作に従うよう修正しました ([Firefox バグ 856140](https://bugzil.la/856140))。
- 標準外であり Firefox 15 から非推奨であった `Blob.mozSlice` を廃止しました ([Firefox バグ 961804](https://bugzil.la/961804))。
- 標準外である `ArchiveReader` および `ArchiveRequest` はウェブ向けに公開しないようになりました ([Firefox バグ 968883](https://bugzil.la/968883))。
- [WebIDL コンストラクター](https://searchfox.org/firefox-main/source/dom/webidl/)を関数として呼び出すことが不可になりました。キーワード `new` を前につけることが必要です。([Firefox バグ 916644](https://bugzil.la/916644))
- {{domxref("HTMLCanvasElement.getContext()")}} メソッドで、アルファ合成を保存しなければならないか否かを定義可能にする、省略可能な第二引数 (`alpha`) をサポートしました。設定しない場合、ピクセルごとのアルファ値は常に `1.0` になります。これによりバックエンドでファストトラックの実装が可能になります。([Firefox バグ 982480](https://bugzil.la/982480))
- `WorkerGlobalScope.console` は通常の {{domxref("console")}} を返すようになり、`WorkerConsole` は削除されました ([Firefox バグ 965860](https://bugzil.la/965860))。
- {{domxref("WEBGL_debug_shaders")}} WebGL 拡張を実装しました ([Firefox バグ 968374](https://bugzil.la/968374))。

### MathML

_変更なし。_

### SVG

- Filter Effects Module より、{{SVGElement("feDropShadow")}} およびそのインターフェイスである {{domxref("SVGFEDropShadowElement")}} をサポートしました ([Firefox バグ 964200](https://bugzil.la/964200))。

### Audio/Video

- Linux において、Gstreamer 1.0 をサポートしました (0.10 に代わり) ([Firefox バグ 806917](https://bugzil.la/806917))。

## セキュリティ

- `<form autocomplete="off">` がパスワードの保存を妨げなくなりました。詳しくは[ログインフィールドの自動補完を管理する](/ja/docs/Web/Security/Practical_implementation_guides/Turning_off_form_autocompletion#managing_autofill_for_login_fields)を参照してください ([Firefox バグ 956906](https://bugzil.la/956906))。

## アドオン開発者と Mozilla 開発者向けの変更点

- `nsIDOMWindowUtils` インターフェイスで、ウィンドウ (任意のタブまたは iframe) から生じた音声の制御を可能にする論理属性 `audioMuted` および `[0.0` , `1.0]` の範囲の浮動小数点数値をとる `audioVolume` 属性をサポートしました。UI はありませんが、アドオンで使用できます。([Firefox バグ 923247](https://bugzil.la/923247))
