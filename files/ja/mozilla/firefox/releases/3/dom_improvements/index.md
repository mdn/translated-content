---
title: Firefox 3 での DOM の改良
slug: Mozilla/Firefox/Releases/3/DOM_improvements
l10n:
  sourceCommit: 0c81cbce5f95a0be935724bcd936f5592774eb3a
---

Firefox 3 では、[ドキュメントオブジェクトモデル](/ja/docs/Web/API/Document_Object_Model) (DOM) に多くの改良が加えられました。特に、他のブラウザーが DOM に追加した拡張機能への対応が強化されています。この記事では、これらの改良を一覧にし、詳細なドキュメントへのリンクを紹介します。

- Internet Explorer の [`clientTop`](/ja/docs/Web/API/Element/clientTop) と [`clientLeft`](/ja/docs/Web/API/Element/clientLeft) DOM 拡張に対応しました。
- [`window.fullScreen`](/ja/docs/Web/API/Window/fullScreen) プロパティは、ウェブコンテンツ内から読み取る場合も含め、どこから読み取っても常に正確な値を返すようになりました。以前は誤って `false` を返していました ([Firefox バグ 127013](https://bugzil.la/127013))。
- [`getClientRects`](/ja/docs/Web/API/Element/getClientRects) と [`getBoundingClientRect`](/ja/docs/Web/API/Element/getBoundingClientRect) DOM 拡張に対応しました（[Firefox バグ 174397](https://bugzil.la/174397) を参照）。
- Internet Explorer の [`elementFromPoint`](/ja/docs/Web/API/Document/elementFromPoint) DOM 拡張に対応しました（[Firefox バグ 199692](https://bugzil.la/199692)）。
- Internet Explorer の [`oncut`](/ja/docs/Web/API/Element/cut_event)、[`oncopy`](/ja/docs/Web/API/Element/copy_event)、[`onpaste`](/ja/docs/Web/API/Element/paste_event) DOM 拡張に対応しました（[Firefox バグ 280959](https://bugzil.la/280959)）。
- 特権コードからのみ使用できるゲッターとして、`Node.nodePrincipal`、`Node.baseURIObject`、`document.documentURIObject` が追加されました。Chrome コードは、ラップされていないコンテンツオブジェクト上でこれらのプロパティを取得または設定してはいけません（たとえば、[`XPCNativeWrapper`](https://web.archive.org/web/20140604075216/https://developer.mozilla.org/en-US/docs/XPCNativeWrapper)<sup>(英語)</sup> の `wrappedJSObject`）。詳細は [Firefox バグ 324464](https://bugzil.la/324464) を参照してください。
- Web Applications 1.0 (HTML5) の [`getElementsByClassName()`](/ja/docs/Web/API/Document/getElementsByClassName) DOM メソッドに対応しました。
- Web Applications 1.0 (HTML5) の [`window.postMessage`](/ja/docs/Web/API/Window/postMessage) DOM メソッドに対応しました。このメソッドを使うと、同じドメインに属するとは限らないウィンドウ間で、明示的な許可に基づく限定的なクライアント側通信を行えるようになります。
- アクセラレーターキーが押されると、`keypress` イベントの `charCode` 値は ASCII 文字に変更されます。それ以外の場合、`charCode` は元の文字を示します（`Shift` の状態を除く）。

## 関連情報

- [Firefox 3 開発者向けリリースノート](/ja/docs/Mozilla/Firefox/Releases/3)
- [Firefox 3 での CSS の改良](https://web.archive.org/web/20210224062716/https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/releases/3/CSS_improvements)<sup>(英語)</sup>
- [DOM](/ja/docs/Web/API/Document_Object_Model)
