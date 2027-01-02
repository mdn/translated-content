---
title: Firefox 24 開発者向けリリースノート
short-title: Firefox 24
slug: Mozilla/Firefox/Releases/24
l10n:
  sourceCommit: 83f4e64da466670c3700110da364546253eae127
---

Firefox 24 は米国時間 2013 年 9 月 17 日にリリースされました。この記事では、ウェブ開発者だけでなく Firefox および Gecko の開発者、アドオン開発者にも役立つ主な変更点を掲載しています。

## ウェブ開発者向けの変更点一覧

### 開発者ツール

- ネットワークインスペクターで、コンテンツ種別 (CSS/画像/フォントなど) による絞り込みと、関連するサイズや読み込み時間の確認ができるようになりました。
- 左側の開発ツールオプションパネルから、JavaScript を一時的に無効化または有効化できるようになりました。
- 拡張機能開発者は、Chrome レベルのスクリプトに新しい[ブラウザーコンソール](https://mihai.sucan.ro/mihai/blog/the-browser-console-is-replacing-the-error-console/)を使用できるようになりました (エラーコンソールを置き換えます)。
- ソースマップ構文が `//@` から `//#` を使用する形式に変更されました ([Firefox バグ 870361](https://bugzil.la/870361))。

### CSS

- {{cssxref("cursor")}} プロパティの値のうち `-moz-zoom-in` と `-moz-zoom-out` の 2 つは、接頭辞を外して `zoom-in` および `zoom-out` になりました ([Firefox バグ 772153](https://bugzil.la/772153))。
- 仕様に合わせ、`not`、`only`、`and`、`or` のキーワードをメディア種別として使用できなくなりました ([Firefox バグ 757554](https://bugzil.la/757554))。

### HTML

- `media.webvtt.enabled` 設定のもとに、{{HTMLElement("track")}} 要素を実装しました ([Firefox バグ 833385](https://bugzil.la/833385))。

### JavaScript

- [アロー関数](/ja/docs/Web/JavaScript/Reference/Functions/Arrow_functions) は、`"use strict"` で明示的に要求されない限り、自動的に厳格モードにならなくなりました ([Firefox バグ 852762](https://bugzil.la/852762))。
- [`String.prototype.repeat`](/ja/docs/Web/JavaScript/Reference/Global_Objects/String/repeat) の JavaScript メソッドを実装しました ([Firefox バグ 815431](https://bugzil.la/815431))。
- {{jsxref("Set")}} オブジェクトの {{jsxref("Set.prototype.values()")}}、{{jsxref("Set/values", "Set.prototype.keys()")}}、{{jsxref("Set.prototype.entries()")}} メソッドを実装しました ([Firefox バグ 869996](https://bugzil.la/869996))。

### DOM

- {{domxref("Range.Range", "Range()")}} コンストラクターをサポートしました ([Firefox バグ 868999](https://bugzil.la/868999))。
- {{domxref("Text.Text", "Text()")}} コンストラクターをサポートしました ([Firefox バグ 869000](https://bugzil.la/869000))。
- {{domxref("Comment.Comment", "Comment()")}} コンストラクターをサポートしました ([Firefox バグ 869006](https://bugzil.la/869006))。
- {{domxref("DocumentFragment.DocumentFragment", "DocumentFragment()")}} コンストラクターをサポートしました ([Firefox バグ 869002](https://bugzil.la/869002))。
- {{domxref("FocusEvent")}} インターフェイスを実装しました ([Firefox バグ 855741](https://bugzil.la/855741))。
- {{domxref("ChildNode.remove()")}} メソッドをサポートしました ([Firefox バグ 856629](https://bugzil.la/856629))。
- {{HTMLElement("track")}} 要素に関するインターフェイスである {{domxref("HTMLTrackElement")}}、{{domxref("TextTrack")}}、{{domxref("TextTrackCue")}}、{{domxref("TextTrackList")}}、{{domxref("TextTrackCueList")}} を、既定値が `false` である設定 `media.webvtt.enabled` のもとに実装しました ([Firefox バグ 833385](https://bugzil.la/833385))。
- {{domxref("Gamepad")}} インターフェイスと {{domxref("Navigator.getGamepads")}} を、既定値が `false` である設定 `dom.gamepad.enabled` のもとに実装しました ([Firefox バグ 690935](https://bugzil.la/690935))。
- デスクトップ版 Firefox に限り、`HTMLCanvasElement.getContext()` の値として `experimental-webgl` に加えて `webgl` をとれるようになりました ([Firefox バグ 870232](https://bugzil.la/870232))。
- {{domxref("HTMLMediaElement")}} の非標準メソッド `mozLoadFrom()` を削除しました ([Firefox バグ 877135](https://bugzil.la/877135))。

### MathML

- {{MathMLElement("math")}} 要素や {{MathMLElement("mrow")}} 要素などで数式の書字方向を制御する `dir` 属性が、{{cssxref("direction")}} の CSS プロパティを使用することと同等になりました。
- 等号 ("=") を[引き延ばせる](/ja/docs/Web/MathML/Reference/Element/mo#stretchy)ようになりました。
- {{MathMLElement("menclose")}} 要素の `notation` 属性に値 `"updiagonalarrow"` を追加しました。

## アドオン開発者と Mozilla 開発者向けの変更点

- Doc Shell に、メディアの再生を無効にする `allowMedia` 属性が追加されました ([Firefox バグ 759964](https://bugzil.la/759964))。
- アプリケーションディレクトリまたはプロファイル内の Sherlock 検索プラグインは読み込まれなくなりました ([Firefox バグ 862143](https://bugzil.la/862143))。

## 関連情報

- [Firefox 24 Aurora リリースノート](https://website-archive.mozilla.org/www.mozilla.org/firefox_releasenotes/en-us/firefox/24.0a2/auroranotes/)
