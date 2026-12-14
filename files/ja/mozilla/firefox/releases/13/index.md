---
title: Firefox 13 開発者向けリリースノート
short-title: Firefox 13
slug: Mozilla/Firefox/Releases/13
l10n:
  sourceCommit: 83f4e64da466670c3700110da364546253eae127
---

Firefox 13 は、米国時間 2012 年 6 月 5 日にリリースされました。この記事では、開発者に影響する Firefox 13 の変更点をまとめています。

## ウェブ開発者向けの変更点一覧

### HTML

- テーブルの [`cellspacing`](/ja/docs/Web/HTML/Reference/Elements/table#cellspacing) 属性は、Quirks モード以外でも Quirks モードと同様に解析するようになりました。これは値をパーセント値で指定した場合に、仕様書で実際はパーセント値が認められていないため代わりにピクセル数として扱うものです。
- {{htmlelement("wbr")}} 要素の双方向テキストに関する動作を修正しました。Unicode の `U+200B ZERO-WIDTH SPACE` 文字と同様の動作になり、従って親要素の双方向性に影響を与えません。
- {{Cssxref(":invalid")}} 擬似クラスを {{htmlelement("form")}} 要素へ適用できるようになりました。

### CSS

- {{cssxref("&lt;angle&gt;")}} の単位 `turn` に対応しました（`rotate()` などの CSS 関数で使用します）。
- {{cssxref("background-position")}} で 3～4 個の値を指定する構文に対応しました。たとえば `right 10px bottom 20px` と指定すると、背景画像を任意の角からずらすことができます。[Firefox バグ 522607](https://bugzil.la/522607) をご覧ください。
- {{cssxref("background-repeat")}} で 2 つの値を指定する構文に対応しました。
- {{cssxref("border-radius","-moz-border-radius*")}} と {{cssxref("box-shadow","-moz-box-shadow")}} への対応が終了しました。代わりに、ウェブ開発者は接頭辞のない `border-radius` または `box-shadow` を使用してください。[Firefox バグ 693510](https://bugzil.la/693510) をご覧ください。
- {{ cssxref("column-fill") }} プロパティが実装されました（接頭辞付き）。

### JavaScript

- ECMAScript 2015 の [`for...of`](/ja/docs/Web/JavaScript/Reference/Statements/for...of) 構造に対応しました。
- ECMAScript 2015 の [`Map`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Map) と [`Set`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Set) オブジェクトに実験的に対応しました。

### DOM

- DOM4 の規定により、{{domxref("Node.cloneNode()")}} メソッドの引数 `deep` は省略可能になりました。
- {{domxref("Window.setTimeout", "setTimeout()")}}、{{domxref("WorkerGlobalScope.setTimeout", "setTimeout()")}}、{{domxref("Window.setInterval()")}}、{{domxref("WorkerGlobalScope.setInterval()")}} の各メソッドは、追加の `lateness` 引数をコールバックルーチンに渡さなくなりました。
- {{domxref("Blob","Blob.mozSlice()")}} メソッドの接頭辞を削除しました。
- {{domxref("Blob")}} コンストラクターに対応しました。
- `globalStorage` への対応を終了しました。
- バックグラウンドの処理の状態や結果を報告するために用いる {{ domxref("DOMRequest") }} インターフェイスを新たに追加しました。
- {{domxref("HTMLOptionElement", "HTMLOptionElement.index()")}} メソッドは、{{HTMLElement("option")}} が {{HTMLElement("datalist")}} HTML 要素の内部にあるときに誤った値 `-1` ではなく `0` を返すようになりました。
- DOM Level 4 で定義された {{domxref("DOMException")}} の一部が実装されました。
- 最新の File API 仕様で定義された {{domxref("DOMError")}} に置き換えるため、{{domxref("FileError")}} インターフェイスが削除されました。
- {{domxref("Range")}} オブジェクトは `RangeException` を発生させず、代わりに DOM 4 で定義された {{domxref("DOMException")}} を使用するようになりました。
- {{domxref("element.getAttributeNS()")}} は、存在しない属性に対して空文字列ではなく常に `null` を返すようになりました。以前は空文字列を返す場合もありました。これは、存在しない属性には空文字列ではなく `null` を返すべきとする現在の DOM 4 仕様に沿った変更です。
- {{domxref("HTMLCanvasElement")}} インターフェイスに標準外の `mozFetchAsStream()` メソッドが追加されました。このメソッドは、要素の画像データを指定した形式で含む入力ストリームを提供します。

### UA 文字列

- Android 版 Firefox の UA 文字列に、フォームファクターを示す [`Tablet` または `Mobile` トークン](/ja/docs/Web/HTTP/Reference/Headers/User-Agent/Firefox#モバイルおよびタブレットの標示)が含まれるようになり、`Fennec` トークンはなくなりました。また、"Gecko/" に続く数値は固定された日付ではなく、Gecko のバージョン番号になりました。
- UA 文字列のバージョン番号に Gecko のパッチ番号やリリース状況が含まれなくなり、常に "X.Y" の形式になりました。X はメジャーリリース番号、Y はマイナーリリース番号です。たとえば "13.0" や "14.1" であり、"14.0.1b1" のような形式ではありません。

### SVG

- {{domxref("SVGStringList")}} DOM インターフェイスで、[`Array`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Array) と同様に添字でアクセスできるようになりました（[Firefox バグ 722071](https://bugzil.la/722071)）。

### WebGL

- [`EXT_texture_filter_anisotropic`](/ja/docs/Web/API/EXT_texture_filter_anisotropic) 拡張に対応しました。異方性テクスチャフィルタリングは、斜めの角度からテクスチャ付きプリミティブを表示する際に、ミップマップテクスチャへアクセスする品質を向上させます。

### MathML

- {{MathMLElement("mtable")}} 要素の `width` 属性に対応しました（[Firefox バグ 722880](https://bugzil.la/722880)）。
- 数式テキストのデフォルトフォントとして [MathJax フォント](https://docs.mathjax.org/en/latest/output/fonts.html)<sup>(英語)</sup> が使用されるようになりました。詳しくは [Mozilla の MathML エンジン用フォント](/ja/docs/Web/MathML/Guides/Fonts)をご覧ください。

### ネットワーク

- SPDY プロトコルがデフォルトで有効になりました。

### 開発者ツール

#### 三次元ビューの改良

- "f" キーを押すと、選択中のノードが見えるように位置を調整することができます。

#### スタイルパネルの改良

- [スタイルパネル](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/index.html#css-pane)<sup>(英語)</sup> でルールの見出しをクリックすると、対応する CSS を [スタイルエディター](https://firefox-source-docs.mozilla.org/devtools-user/style_editor/index.html)<sup>(英語)</sup> で開くようになりました。
- [スタイルパネル](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/index.html#css-pane)<sup>(英語)</sup> でルールを右クリックすると、そのルールをクリップボードへコピーできるようになりました。
- 未知のプロパティ名や誤った値を入力すると、プロパティの隣に警告アイコンを表示します。

#### スクラッチパッドの改良

- スクラッチパッドのヘルプメニューに、MDN のスクラッチパッドに関する文書を開く項目が追加されました。

## Mozilla 開発者とアドオン開発者向けの変更点

### 互換性情報

Firefox 13 以降、Windows 版 Firefox には Windows XP Service Pack 2 以降が必要です。そのため、Windows 2000 やそれ以前のバージョンの Windows XP では動作しません。

### JavaScript コードモジュール

#### source-editor.jsm

- ソースエディター API にダーティフラグへの対応が追加されました。
- ソースエディターは、Orion を使用せずに {{HTMLElement("textarea")}} に切り替える動作に対応しなくなりました。
- エディターが `focus` イベントと `blur` イベントを公開するようになりました。
- [`getIndentationString()`](https://web.archive.org/web/20210620193439/https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/source-editor.jsm#getIndentationString%28%29)<sup>(英語)</sup> メソッドが追加されました。このメソッドは、エディターでテキストのインデントに使用する文字列を返します。
- ソースエディターでブレークポイントのリストを管理し、オン/オフを切り替えるユーザーインターフェイスを表示できるようになりました。ただし、ブレークポイント自体は実装されていません。実際に動作させるには、デバッガーのコードを記述する必要があります。
- `highlightCurrentLine` 設定オプションを使って現在行を強調表示する機能に対応しました。

### ARIA

- CSS プロパティ {{cssxref("margin-left")}}、{{cssxref("margin-right")}}、{{cssxref("margin-top")}}、{{cssxref("margin-bottom")}} はすべて、同じ名前の ARIA オブジェクト属性に反映されます。詳しくは [Gecko オブジェクト属性](https://web.archive.org/web/20210120101715/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/Accessibility/AT-APIs/Gecko/Attrs)<sup>(英語)</sup> をご覧ください。

### インターフェイスの変更

- `nsIScreen` インターフェイスが、新たに属性 `rotation` を通して回転の制御に対応しました。
- `nsIPrefBranch2` インターフェイスが `nsIPrefBranch` に統合されました（[Firefox バグ 718255](https://bugzil.la/718255)）。
- 新しいメッセージマネージャーのウェイクアップサービスが導入され、`nsIMessageWakeupService` で実装されました（[Firefox バグ 591052](https://bugzil.la/591052)）。
- 以前のバージョンの Gecko で削除されたエイリアス `MozOpacity`、`MozOutline`、`MozOutlineStyle`、`MozOutlineWidth`、`MozOutlineOffset`、および `MozOutlineColor` を、`nsIDOMCSS2Properties` から削除しました。これは、エイリアスを削除した当初に行うべきでした。
- `nsINavHistoryQueryOptions` の `excludeItemIfParentHasAnnotation` 属性と、対応するクエリー操作が削除されました。この属性はライブブックマークに対応するために存在しましたが、ライブブックマークはすでに存在しません。
