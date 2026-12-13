---
title: Firefox 1.5 開発者向け情報
short-title: Firefox 1.5
slug: Mozilla/Firefox/Releases/1.5
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

[Gecko](/ja/docs/Glossary/Gecko) 1.8 エンジンを基盤とする Firefox 1.5 では、すでに最高水準だった標準への対応がさらに強化され、次世代のウェブアプリケーションを実現する新機能が追加されました。CSS2 と CSS3、[SVG](/ja/docs/Web/SVG) 1.1 と [`<canvas>`](/ja/docs/Web/API/Canvas_API) によるスクリプトから操作・プログラムできる二次元グラフィック API、[XForms](/ja/docs/Glossary/XForms) と XML イベントへの対応が強化され、多くの DHTML、JavaScript、DOM の機能も拡張されています。

## 開発ツール

Firefox 1.5 向けの開発を支援するさまざまなツールやブラウザー拡張機能を利用できます。

- [DOM インスペクター](https://firefox-source-docs.mozilla.org/devtools-user/dom_property_viewer/index.html): 文書を直接編集せずに調査・変更できるツールです。Firefox 1.5 では、カスタムインストールで「開発ツール」を選ぶとインストールできます。
- JavaScript コンソール: JavaScript コードを作成・テストできるほか、ページ上の JavaScript と CSS のエラーを確認できます。
- ページのソース表示では、構文強調表示と検索機能を利用できます。
- [ブラウザー拡張機能](https://addons.mozilla.org/en-US/firefox/search/?q=Developer%20Tools)には、[FireBug](https://web.archive.org/web/20061205073236/http://www.joehewitt.com/software/firebug/)、[ウェブ開発ツールバー](https://addons.mozilla.org/en-US/firefox/addon/web-developer/)、[Live HTTP Headers](https://web.archive.org/web/20200628024648/http://livehttpheaders.mozdev.org/)、[HTML Validator](https://validator.w3.org/)など、さまざまな拡張機能があります。

> [!NOTE]
> 現在 Firefox 1.5 に対応していない拡張機能もあり、それらは自動的に無効になります。

## 概説

Firefox 1.5 での新機能のいくつかを紹介します。

### ウェブサイトおよびウェブアプリケーションの開発者向け

- XHTML での SVG 対応
  - : XHTML ページで SVG を使用できます。JavaScript と CSS を使い、通常の XHTML と同じように画像を操作できます。Firefox における SVG 実装の状況と既知の問題については、[Firefox での SVG](https://web.archive.org/web/20210413180914/https://developer.mozilla.org/en-US/docs/Web/SVG/SVG_1.1_Support_in_Firefox)<sup>(英語)</sup>を参照してください。
- [キャンバスを使ったグラフィックの描画](/ja/docs/Web/API/Canvas_API/Tutorial)
  - : 新しい `<canvas>` 要素について、Firefox でグラフやほかのオブジェクトをどのように描画するかを学べます。
- [CSS3 の段組み](/ja/docs/Web/CSS/Guides/Multicol_layout/Using)
  - : [CSS3](/ja/docs/Web/CSS) で提案されている自動複数段組みテキストレイアウトへの新たな対応について学べます。
- [Firefox 1.5 のキャッシュの使用](/ja/docs/Mozilla/Firefox/Releases/1.5/Using_Firefox_1.5_caching)
  - : `bfcache` と、進む・戻る機能をどのように高速化したかについて学習します。

### XUL と拡張機能の開発者向け

- [拡張機能の作成](/ja/docs/Mozilla/Add-ons)
  - : このチュートリアルでは、Firefox 向けのごく基本的な拡張機能を作成する手順を説明します。Firefox 1.5 の拡張機能マネージャーに追加された、新しい拡張機能の作成をさらに簡単にする機能については、[MozillaZine ナレッジベースの別のチュートリアル](http://kb.mozillazine.org/Getting_started_with_extension_development)<sup>(英語)</sup>も参照してください。
- [XPCNativeWrapper](https://web.archive.org/web/20140604075216/https://developer.mozilla.org/en-US/docs/XPCNativeWrapper)<sup>(英語)</sup>
  - : `XPCNativeWrapper` は、オブジェクトをラップして[特権コードから安全にアクセスできる](https://web.archive.org/web/20130905110328/https://developer.mozilla.org/en-US/docs/Safely_accessing_content_DOM_from_chrome)<sup>(英語)</sup>ようにする方法です。すべてのバージョンの Firefox で利用できますが、Firefox 1.5 (Gecko 1.8) から動作が多少変更されました。
- [設定システム](https://web.archive.org/web/20210620034317/https://developer.mozilla.org/en-US/docs/Mozilla/Preferences/Preferences_system)<sup>(英語)</sup>
  - : 新しいウィジェットを使うと、より少ない JavaScript コードでオプションウィンドウを簡単に作成できます。
- [XUL JavaScript での国際文字](https://web.archive.org/web/20210126100844/https://developer.mozilla.org/en-US/docs/Archive/Mozilla/XUL/International_characters_in_XUL_JavaScript)<sup>(英語)</sup>
  - : XUL JavaScript ファイルに {{Glossary("ASCII")}} 以外の文字を含められるようになりました。
- [Tree API の変更](https://web.archive.org/web/20210414021241/https://developer.mozilla.org/en-US/docs/Archive/Mozilla/XUL/Tree_Widget_Changes)<sup>(英語)</sup>
  - : XUL の `<tree>` 要素にアクセスするためのインターフェイスが変更されました。
- [Firefox 1.5 での XUL の変更](https://web.archive.org/web/20200812075014/https://developer.mozilla.org/en-US/docs/Archive/Mozilla/XUL/XUL_Changes_for_Firefox_1.5)<sup>(英語)</sup>
  - : XUL の変更点の概要です。

### ネットワーク関連の変更

- 証明書の確認プロンプトをチャネルごとに上書きできるようになりました。これは、`nsIChannel` の `notificationCallbacks` にインターフェイスリクエスターを設定し、`nsIBadCertListener` のインターフェイスを提供することで実現します。
- `nsIWebBrowserPersist` のリスナーは、`nsIInterfaceRequestor::GetInterface` を実装できるようになりました。これにより、チャネルから要求される可能性のあるすべてのインターフェイスを提供できます。これには `nsIProgressEventSink` も含まれますが、このインターフェイスは `nsIWebProgressListener` と重複するため、あまり有用ではありません。ここで有用なインターフェイスには、`nsIChannelEventSink` と `nsIBadCertListener` があります。
- `XMLHttpRequest` を含む拡張機能やほかの Necko 利用者は、`Cookie` ヘッダーを明示的に設定できるようになり、Necko がそのヘッダーを置き換えることはありません。保存済み Cookie は明示的に設定されたヘッダーとマージされ、明示的に設定された値が保存済み Cookie より優先されます。

## 新しいエンドユーザー向け機能

### ユーザー体験

- **ブラウザーのナビゲーションを高速化**: 戻る・進むボタンの性能が向上しました。
- **ブラウザータブをドラッグ＆ドロップで並べ替え**
- **辞書検索用に Answers.com を検索エンジン一覧に追加**
- **製品の使いやすさを改善** エラーページの説明の充実、オプションメニューの再設計、RSS の検出、「セーフモード」の操作性向上などが含まれます。
- **アクセシビリティ対応を改善** DHTML のアクセシビリティ対応などが含まれます。
- **ウェブサイトの問題を報告するウィザード** Firefox で動作しないウェブサイトを報告できます。
- **Mac OS X への対応を改善** バージョン 10.2 以降に対応し、Safari や Mac Internet Explorer からプロファイルを移行できます。

### セキュリティーとプライバシー

- **自動更新** により、製品の更新が簡単になりました。更新通知が目立つようになり、Firefox 本体の更新サイズが 0.5MB 以下になる場合もあります。拡張機能の更新機能も改善されました。
- **ポップアップブロックを改善**
- **個人データの消去** メニュー項目またはキーボードショートカットから、個人データをすばやく簡単に削除できるようになりました。

### オープンなウェブ標準への対応

Firefox は、プラットフォーム間で一貫した実装により、ウェブ標準への対応で業界をリードし続けます。対象となる標準は次のとおりです。

- ハイパーテキストマークアップ言語 ([HTML](/ja/docs/Web/HTML)) と拡張ハイパーテキストマークアップ言語 ([XHTML](/ja/docs/Glossary/XHTML)): [HTML 4.01](https://www.w3.org/TR/html401/) と [XHTML 1.0/1.1](https://www.w3.org/TR/xhtml1/)
- カスケーディングスタイルシート ([CSS](/ja/docs/Web/CSS)): [CSS レベル 1](https://www.w3.org/TR/CSS1/)、[CSS レベル 2](https://www.w3.org/TR/CSS22/) と [CSS レベル 3](https://www.w3.org/Style/CSS/current-work.html) の一部
- ドキュメントオブジェクトモデル ([DOM](/ja/docs/Web/API/Document_Object_Model)): [DOM レベル 1](https://www.w3.org/TR/DOM-Level-1/)、[DOM レベル 2](https://www.w3.org/DOM/DOMTR#dom2) と [DOM レベル 3](https://www.w3.org/DOM/DOMTR#dom3) の一部
- 数式マークアップ言語: [MathML バージョン 2.0](https://www.w3.org/Math/)
- 拡張マークアップ言語 ([XML](/ja/docs/Web/XML)): [XML 1.0](https://www.w3.org/TR/xml/)、[XML 名前空間](https://www.w3.org/TR/xml-names/)、[XML 文書へのスタイルシートの関連付け 1.0](https://www.w3.org/TR/xml-stylesheet/)、[XML のフラグメント識別子](https://lists.w3.org/Archives/Public/www-xml-linking-comments/2001AprJun/att-0074/NOTE-FIXptr-20010425.htm)
- XSL 変換 ([XSLT](/ja/docs/Web/XML/XSLT)): [XSLT 1.0](https://www.w3.org/TR/xslt-10/)
- XML パス言語 ([XPath](/ja/docs/Web/XML/XPath)): [XPath 1.0](https://www.w3.org/TR/xpath-10/)
- リソース記述フレームワーク ([RDF](/ja/docs/Glossary/RDF)): [RDF](https://www.w3.org/RDF/)
- シンプルオブジェクトアクセスプロトコル (SOAP): [SOAP 1.1](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/)
- [JavaScript](/ja/docs/Web/JavaScript) 1.6 ([ECMA-262 第 3 版](https://ecma-international.org/publications-and-standards/standards/ecma-262/) に基づく)

Firefox 1.5 は、データ転送プロトコル (HTTP/FTP/SSL/TLS など)、多言語文字データ (Unicode)、画像 (GIF/JPEG/PNG/SVG など) に対応し、世界で最も広く使われているスクリプト言語の最新版である [JavaScript 1.6](https://web.archive.org/web/20210623231028/https://developer.mozilla.org/en-US/docs/Archive/Web/JavaScript/New_in_JavaScript/1.6)<sup>(英語)</sup>にも対応しています。

## Firefox 1.0 以降の変更

2004 年 11 月 9 日の最初のリリース以降、Firefox には多くの変更が加えられてきました。新機能が数多く追加され、バグ修正も進められています。変更点の詳しい一覧は [squarefree.com](https://www.squarefree.com/burningedge/releases/1.5-comprehensive.html) で確認できます。
