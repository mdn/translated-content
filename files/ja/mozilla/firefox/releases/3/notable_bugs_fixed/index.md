---
title: Firefox 3 で修正された重要なバグ
slug: Mozilla/Firefox/Releases/3/Notable_bugs_fixed
l10n:
  sourceCommit: 0c81cbce5f95a0be935724bcd936f5592774eb3a
---

この記事では、Firefox 3 で修正された重要なバグのうち、ドキュメントからは必ずしも明らかでないものを一覧にします。

- オーバーレイの構文解析中にエラーが発生すると、オーバーレイは適用されません。構文解析エラーはエラーコンソールに記録されます（[Firefox バグ 335755](https://bugzil.la/335755)）。
- メニューまたはメニューに似た要素に適用されたバインディングの内部に、`<menupopup>` 要素を配置できるようになりました（[Firefox バグ 345896](https://bugzil.la/345896)）。
- ボタンの `dlgType` プロパティが正しく動作するようになりました（[Firefox バグ 308591](https://bugzil.la/308591)）。
- {{ Domxref("event.initEvent") }} の引数 `canBubble` が正しく動作するようになり、バブリングしないイベントを発生させられるようになりました（[Firefox バグ 330190](https://bugzil.la/330190)）。
- `DOMAttrModified` イベントが、名前空間付き属性を正しく処理するようになりました（[Firefox バグ 362391](https://bugzil.la/362391)）。
- `<?xml-stylesheet ?>` のような XML 処理命令が、XUL 文書の DOM に追加されるようになりました。そのため、{{ Domxref("Node.firstChild", "document.firstChild") }} がルート要素とは限りません。代わりに {{ Domxref("document.documentElement") }} を使用してください。また、`<?xml-stylesheet ?>` と `<?xul-overlay ?>` の処理命令は、文書プロローグ以外では効果を持たなくなりました（[Firefox バグ 319654](https://bugzil.la/319654)）。
- XUL の要素と文書に [`getElementsByAttributeNS()`](https://web.archive.org/web/20201210015651/https://developer.mozilla.org/en-US/docs/Archive/Mozilla/XUL/Method/getElementsByAttributeNS)<sup>(英語)</sup> 関数が追加されました（[Firefox バグ 239976](https://bugzil.la/239976)）。
- XUL 文書内で要素を移動または削除しても、イベントリスナーが保持されるようになりました（[Firefox バグ 286619](https://bugzil.la/286619)）。
- 表示されていない文書でも変異イベントが発生するようになりました（[Firefox バグ 201236](https://bugzil.la/201236)）。
- 要素が誤った順序で描画されるさまざまな問題が修正されました（[Firefox バグ 317375](https://bugzil.la/317375)）。
- [`getElementsByTagName()`](/ja/docs/Web/API/Element/getElementsByTagName) が、タグ名に名前空間接頭辞を含む要素を持つサブツリーでも正しく動作するよう修正されました（[Firefox バグ 206053](https://bugzil.la/206053)）。
- `DOMNodeInserted` と `DOMNodeRemoved` イベントが、正しいノードで発生するようになりました（[Firefox バグ 367164](https://bugzil.la/367164)）。
- 正規表現の特殊文字の 1 つである `\d` が、基本ラテン文字の数字（`[0-9]`）だけに一致するよう修正されました（[Firefox バグ 378738](https://bugzil.la/378738)）。
- `image-sniffing-services` カテゴリーにより、拡張機能として実装された画像デコーダーが、誤った MIME タイプで送られた画像を正しくデコードできるようになりました（[Firefox バグ 391667](https://bugzil.la/391667)）。
- フォームコントロール上で右クリックしても、デフォルトではコンテキストメニューが表示されなくなりました（[Firefox バグ 404536](https://bugzil.la/404536)）。場合に応じてこの機能を有効にする方法については、[フォームコントロールにコンテキストメニューを提供する](https://web.archive.org/web/20210612231358/https://developer.mozilla.org/en-US/docs/Archive/Add-ons/Offering_a_context_menu_for_form_controls)<sup>(英語)</sup>を参照してください。

## 関連情報

- [Firefox 3 開発者向けリリースノート](/ja/docs/Mozilla/Firefox/Releases/3)
