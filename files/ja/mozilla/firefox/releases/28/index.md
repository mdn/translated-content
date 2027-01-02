---
title: Firefox 28 開発者向けリリースノート
short-title: Firefox 28
slug: Mozilla/Firefox/Releases/28
l10n:
  sourceCommit: 83f4e64da466670c3700110da364546253eae127
---

Firefox 28 は米国時間 2014 年 3 月 18 日にリリースされました。この記事では、ウェブ開発者だけでなく Firefox や Gecko の開発者、アドオン開発者にも役立つ主な変更点を掲載しています。

## ウェブ開発者向けの変更点

### 開発者ツール

- `console.exception` メソッドを追加しました ([Firefox バグ 922214](https://bugzil.la/922214))。
- {{domxref("console/assert_static", "console.assert()")}} メソッドを追加しました ([Firefox バグ 760193](https://bugzil.la/760193))。
- アプリマネージャー: 新しいマニフェストエディターを追加しました。
- アプリマネージャー: アプリのデバッグ用のツールボックスを、アプリマネージャーの UI 内に組み込みました。
- ウェブコンソール: 「スプリットコンソール」モードを追加しました。Escape キーを押すと、他のツール内にコンソールをすばやく開きます。
- ウェブコンソール: 出力エリア用の Dark テーマを追加しました。
- デバッガー: ミニファイされた JavaScript の整形。
- デバッガー: 変数にマウスポインターを乗せるか変数をクリックすると、現在の値をポップアップで表示します。
- インスペクター: ルールビューでのカラーピッカーや、さまざまなツールチップを追加しました。
- ブラウザーツールボックス: アドオンやプラットフォームの開発者が、ブラウザー自身を対象にしてほぼすべての開発ツールを使用できるようになりました。

詳しくは[こちらの投稿](https://hacks.mozilla.org/2013/12/split-console-pretty-print-minified-js-and-more-firefox-developer-tools-episode-28/)をご覧ください。

### CSS

- 複数行の[フレックスボックスレイアウト](/ja/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts)に対応しました ([Firefox バグ 939901](https://bugzil.la/939901))。
- 東アジア言語での長い表記に対応する[カウンタースタイル](/ja/docs/Web/CSS/Reference/Properties/list-style-type)を実装しました ([Firefox バグ 934072](https://bugzil.la/934072))。
- {{cssxref("background-blend-mode")}} プロパティの実験的な対応を追加しましたが、デフォルトでは無効です ([Firefox バグ 841601](https://bugzil.la/841601))。
- {{cssxref("font-variant-ligatures")}} プロパティに値 `none` を追加しました ([Firefox バグ 913264](https://bugzil.la/913264))。
- 擬似要素で {{cssxref(":hover")}} ユーザーアクション擬似クラスをサポートしました ([Firefox バグ 922669](https://bugzil.la/922669))。

### HTML

- `<input type=color>` および `<input type=number>` を実装しましたが、デフォルトでは無効です。

### JavaScript

- ECMAScript 2015 の実装が続いています。
  - `Array` の新たなメソッド、 {{jsxref("Array.prototype.entries()")}} および {{jsxref("Array.prototype.keys()")}} を実装しました ([Firefox バグ 894658](https://bugzil.la/894658))。

- {{jsxref("Object.getOwnPropertyNames()")}} が {{jsxref("Error")}} オブジェクトの未解決のプロパティを参照できないバグを修正しました ([Firefox バグ 724768](https://bugzil.la/724768))。

### インターフェイス/API/DOM

- `HTMLVideoElement.canPlayType('video/webm')` が `maybe` を返すようになりました ([Firefox バグ 884275](https://bugzil.la/884275))。
- {{domxref("DocumentFragment.getElementById()")}} メソッドを実装しました。例: `document.createDocumentFragment().getElementById()` ([Firefox バグ 933193](https://bugzil.la/933193))
- {{domxref("KeyboardEvent.repeat")}} 属性を実装しました ([Firefox バグ 600117](https://bugzil.la/600117))。
- {{domxref("File")}} コンストラクターを実装しました。例: `new File(["foo"], "foo.txt")` ([Firefox バグ 819900](https://bugzil.la/819900))
- プライバシー上の理由により、{{domxref("Navigator.plugins")}} が列挙可能ではなくなりました ([Firefox バグ 757726](https://bugzil.la/757726))。
- {{domxref("Window.screenX")}} 属性および {{domxref("Window.screenY")}} 属性が CSS ピクセル値を返すようになりました (デバイスピクセル値は返しません) ([Firefox バグ 943668](https://bugzil.la/943668))。
- `CanvasRenderingContext2D.drawSystemFocusRing()` メソッドおよび {{domxref("CanvasRenderingContext2D/drawFocusIfNeeded", "CanvasRenderingContext2D.drawCustomFocusRing()")}} メソッドを実装しました。両方を有効にするには、設定項目 `canvas.focusring.enabled` を `true` に設定しなければなりません ([Firefox バグ 540456](https://bugzil.la/540456))。
- `willReadFrequently` コンテキスト属性が "`2d`" キャンバスコンテキストで実装されました ({{domxref("HTMLCanvasElement.getContext()")}} を参照) ([Firefox バグ 884226](https://bugzil.la/884226))。
- 次の `NavigatorID` の属性やメソッドが {{domxref("WorkerNavigator")}} に実装され、ワーカーで使用できるようになりました: {{domxref("Navigator.appCodeName")}}, {{domxref("Navigator.product")}}, {{domxref("Navigator.taintEnabled")}} ([Firefox バグ 925847](https://bugzil.la/925847))。
- {{domxref("Element/previousElementSibling" , "previousElementSibling")}} および {{domxref("Element/nextElementSibling" , "nextElementSibling")}} の各プロパティが互換性の問題により、 {{domxref("DocumentType")}} から削除されました ([Firefox バグ 932501](https://bugzil.la/932501))。

### MathML

- `mathvariant` 属性への対応を追加しました ([Firefox バグ 114365](https://bugzil.la/114365))。

### SVG

_変更なし。_

### Audio/Video

- WebM で Opus に対応しました ([Firefox バグ 887978](https://bugzil.la/887978))。
- VP9 ビデオデコーダをサポートしました ([Firefox バグ 833023](https://bugzil.la/833023))。

### ネットワーク

- `SPDY/2` のサポートを廃止しました。

## アドオンおよび Mozilla 開発者向けの変更点

- `DeferredTask.jsm` のインターフェイスを変更しました。また `isPending()`、`start()`、`flush()`、`cancel()` の各メソッドを削除しました ([Firefox バグ 940408](https://bugzil.la/940408))。

## セキュリティ

- sandbox 化した iframe では、CSP が適用されていませんでした。これを修正しました ([Firefox バグ 886164](https://bugzil.la/886164))。
- CSP 1.1 の試験的なディレクティブ `script-nonce` を実装しました。この機能を有効にするには、設定項目 `security.csp.experimentalEnabled` を `true` に設定してください ([Firefox バグ 855326](https://bugzil.la/855326))。
