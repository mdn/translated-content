---
title: Firefox 3.6 用拡張機能の更新
slug: Mozilla/Firefox/Releases/3.6/Updating_extensions
l10n:
  sourceCommit: 2591a9b59de88401a2ef0fb7d0b8d0281e3f5376
---

この記事では、拡張機能を Firefox 3.6 で正しく動作させるために更新する拡張機能開発者に役立つ情報を提供します。

## ユーザーインターフェイスの変更

[要素（リンクや画像を含む）を右クリックしても、「プロパティ」メニュー項目が表示されなくなりました。](https://bugzil.la/513147) プロパティダイアログボックスはほとんどのユーザーにとって役立たないため、削除されました。このメニュー項目に何らかの形で拡張機能がアクセスする場合は、独自に追加するコードに修正するか、独自のコンテキストメニュー項目を直接追加する必要があります。

## アドオンパッケージの変更

無効化されているアドオンでもアイコンを表示できるようにするため、Gecko 1.9.2 ではアドオンのルートディレクトリーにある `icon.png` という名前のアイコンを自動検出して使用する機能が追加されました。これは、アドオンが無効化されている場合、またはマニフェストに `iconURL` 項目がない場合に使用されます。

## HTML 5 準拠の改善

HTML および XHTML 文書に対する DOM レベル 2 のビューが、HTML5 に従って統合されました。

- [`localName`](/ja/docs/Web/API/Element/localName) DOM プロパティは、HTML 要素ノードの名前を小文字で返すようになりました。以前は HTML 文書では大文字で返していました（HTML 文書では、DOM レベル 1 の [`tagName`](/ja/docs/Web/API/Element/tagName) は引き続き大文字で返します）。
- [`namespaceURI`](/ja/docs/Web/API/Element/namespaceURI) DOM プロパティは、HTML 要素ノードで `"http://www.w3.org/1999/xhtml"` を返すようになりました。以前は HTML 文書で `null` を返していました。
- `document.createElementNS(null, "FOO")` は、HTML 文書で HTML 要素ノードを作成しなくなりました。`document.createElement("FOO")`
  または `document.createElementNS("http://www.w3.org/1999/xhtml", "foo")` は、
  HTML 文書でも引き続き動作します。
- XPath の [`name`](/ja/docs/Web/XML/XPath/Reference/Functions/name) および [`local-name`](/ja/docs/Web/XML/XPath/Reference/Functions/local-name) 関数は、HTML 要素の名前を小文字で返します。以前は HTML 文書で大文字で返していました。

アップグレード時に最も起こりやすい問題は、`if (elt.localName === "FOO")` というパターンです。

### 例: 要素が HTML の img 要素かどうかを検査

#### Firefox 3.6、text/html および application/xhtml+xml の両方

`if (elt.localName === "img" && elt.namespaceURI === "http://www.w3.org/1999/xhtml")`

#### Firefox 3.5 および 3.6、SVG などの外部要素をスクリプトで挿入しない拡張機能提供の text/html のみ

`if (elt.tagName === "IMG")`

#### Firefox 3.5 および 3.6、text/html および application/xhtml+xml の両方

`if (elt instanceof HTMLImageElement)`

## contents.rdf は非対応

Gecko 1.9.2 で Chrome 登録の古い `contents.rdf` メソッドの対応が削除され、Firefox 3.6 でも対応しなくなりました。そのため、contents.rdf を使用するアドオンはインストールできなくなります。

[chrome.manifest](https://web.archive.org/web/20191029205045/https://developer.mozilla.org/en-US/docs/Mozilla/Chrome_Registration) を XPI に含めてください。

> [!NOTE]
> 古い contents.rdf メソッドを使用して Chrome を登録したアドオンは、一度インストールされている場合は引き続き動作します。インストールマニフェストを使用するよう更新した後にインストールが正常に動作することを確認するため、アドオンを実際に削除して再インストールし、テストしてください。
