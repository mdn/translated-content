---
title: Firefox 23 開発者向けリリースノート
short-title: Firefox 23
slug: Mozilla/Firefox/Releases/23
l10n:
  sourceCommit: 83f4e64da466670c3700110da364546253eae127
---

## ウェブ開発者向けの変更点一覧

### 開発者ツール

- 開発者ツールにネットワークパネルを追加しました。ウェブコンソールの「ネットワーク」ビューより詳細な情報を表示します。
- ウェブコンソールを「コンソール」に改名し、セキュリティエラーや警告をフィルタリングする設定を追加しました。
- ツールボックスの新しい設定から、機能を無効にしたり、ライト/ダークテーマを切り替えたり、Chrome デバッグやリモートデバッグを有効にしたりできるようになりました。

### HTML

- `<blink>` 要素への対応を完全に終了しました。`<blink>` タグは {{domxref("HTMLUnknownElement")}} インターフェイスを実装します ([Firefox バグ 857820](https://bugzil.la/857820))。
- {{HTMLElement("input")}} 要素の `range` 型 ([`<input type="range">`](/ja/docs/Web/HTML/Reference/Elements/input/range)) をデフォルトで有効にしました ([Firefox バグ 841950](https://bugzil.la/841950))。

### JavaScript

- [`Object.defineProperty`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty) メソッドが、[`Array`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Array) オブジェクトの `length` プロパティの再定義に使用できるようになりました。
- ウィンドウの移動やコンテキストメニューの置き換えを許可するオプションなど、JavaScript を無効にする各種オプションが削除されました。JavaScript は引き続き、`about:config` で `javascript.enabled` をダブルクリックすれば無効にできます。

### DOM

- D3E の [`KeyboardEvent.key`](/ja/docs/Web/API/KeyboardEvent/key) に、文字を入力しないキーについてのみ対応しました ([Firefox バグ 842927](https://bugzil.la/842927))。
- 更新された DOM 仕様書に従い、{{domxref("DOMImplementation.createHTMLDocument")}} の `title` 引数が省略可能になりました。
- サイドバーパネルを追加する機能 (`window.sidebar.addPanel`) を削除しました ([Firefox バグ 691647](https://bugzil.la/691647))。
- 接頭辞のない {{domxref("Window.requestAnimationFrame")}} および {{domxref("Window.cancelAnimationFrame")}} メソッドが追加されました。接頭辞のない {{domxref("Window.requestAnimationFrame")}} のコールバックは {{domxref("DOMHighResTimeStamp")}} を引数として受け取り、接頭辞付きの版のコールバックはミリ秒単位のタイムスタンプを受け取ります ([Firefox バグ 704063](https://bugzil.la/704063)、[Firefox バグ 753453](https://bugzil.la/753453))。
- {{domxref("window.alert")}} および {{domxref("window.confirm")}} のテキスト引数が省略可能になりました ([Firefox バグ 861605](https://bugzil.la/861605))。
- 仕様書から削除された `HTMLMediaElement.initialTime` プロパティに対応しなくなりました ([Firefox バグ 742537](https://bugzil.la/742537))。
- {{domxref("AnimationEvent.AnimationEvent", "AnimationEvent()")}} コンストラクターを追加しました ([Firefox バグ 848293](https://bugzil.la/848293))。
- {{domxref("AnimationEvent.pseudoElement")}} プロパティを実装しました ([Firefox バグ 848293](https://bugzil.la/848293))。
- {{domxref("TransitionEvent.TransitionEvent", "TransitionEvent()")}} コンストラクターを追加しました ([Firefox バグ 848291](https://bugzil.la/848291))。
- {{domxref("TransitionEvent.pseudoElement")}} プロパティを実装しました ([Firefox バグ 848291](https://bugzil.la/848291))。
- 標準外の `TransitionEvent.initTransitionEvent()` および `AnimationEvent.initAnimationEvent()` を削除しました ([Firefox バグ 868751](https://bugzil.la/868751))。

### WebRTC

- `RTCIceServer.url` プロパティにユーザー名（例: `stun:username@stunserver.example.com`）を含める代わりに、新しい `RTCIceServer.username` プロパティを使う必要があります。

### CSS

- `text-decoration: blink;` の点滅効果を廃止しましたが、値そのものは現在も有効です ([Firefox バグ 857820](https://bugzil.la/857820))。
- フロー内の {{cssxref("::after")}} 擬似要素や {{cssxref("::before")}} 擬似要素は、flex アイテムになりました ([Firefox バグ 867454](https://bugzil.la/867454))。
- [ビューポート単位](/ja/docs/Web/CSS/Reference/Values/length#relative_length_units_based_on_viewport) の計算方法が変更されました。`overflow:auto` の場合、スクロールバーが占める空間はビューポートから差し引かれませんが、`overflow:scroll` の場合は差し引かれます ([Firefox バグ 811403](https://bugzil.la/811403))。

### MathML

- {{MathMLElement("mspace")}} 要素の負の幅に対応しました ([Firefox バグ 717546](https://bugzil.la/717546))。
- {{MathMLElement("semantics")}} 要素は MathML3 仕様で述べられているとおりに、表示する子要素を決めるようになりました。

### セキュリティ

- 混在コンテンツのブロック: Firefox は、保護された (https) ページで保護されていない (http) リソースを読み込まなくなりました ([Firefox バグ 834836](https://bugzil.la/834836))。
- [CSP](/ja/docs/Web/HTTP/Guides/CSP) 1.0 ポリシーの標準構文を実装し、ポリシーをデフォルトで適用するようになりました。

## アドオン開発者と Mozilla 開発者向けの変更点

### Firefox 開発者ツール

`chrome://browser/content/debugger.xul` にオーバーレイを適用するアドオンは、今後は `chrome://browser/content/devtools/debugger.xul` にも適用する必要があります。互換性のため、`chrome.manifest` で両方のファイルへの参照を追加できます。

## 関連情報

- [Firefox 23 Aurora リリースノート](https://website-archive.mozilla.org/www.mozilla.org/firefox_releasenotes/en-us/firefox/23.0a2/auroranotes/)<sup>(英語)</sup>
