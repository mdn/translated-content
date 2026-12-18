---
title: Firefox 3.6 用テーマの更新
slug: Mozilla/Firefox/Releases/3.6/Updating_themes
l10n:
  sourceCommit: 2591a9b59de88401a2ef0fb7d0b8d0281e3f5376
---

この記事は、テーマの作成者が Firefox 3.5 対応のテーマを Firefox 3.6 対応に更新するための手引きです。

## Chrome 登録の変更

[`contents.rdf` はサポートされなくなりました](https://www.oxymoronical.com/blog/2009/06/Farewell-contentsrdf/)。代わりに `chrome.manifest` を使用してください。

## 空テキストのスタイル指定

XUL テキストボックスには `empty` 属性がなくなり、代わりに `isempty` 属性があります。そのため、`textbox[empty="true"]` の代わりに `textbox[isempty="true"]` を使用してください。

## 右書き UI 対応

`[chromedir="rtl"]` および `[chromedir="ltr"]` セレクターは廃止され、多くの要素では動作しなくなりました。代わりに、新しい {{ cssxref(":-moz-locale-dir_rtl", ":-moz-locale-dir(rtl)") }} セレクターおよび {{ cssxref(":-moz-locale-dir_ltr", ":-moz-locale-dir(ltr)") }} セレクターを使用してください。[RTL ロケールでテーマが動作することの確認](https://web.archive.org/web/20210509011412/https://developer.mozilla.org/en-US/docs/Archive/Themes/Making_sure_your_theme_works_with_RTL_locales)も参照してください。

## クロスプラットフォームのタブブラウザーのスタイル指定

タブブラウザーの実装には Mac 固有の `tabs-closebutton-box` がなくなりました。代わりに、すべてのプラットフォームでタブバーの構成要素を示す同じ名前を使用します。

## 全画面表示ツールバーボタン

ツールバーのカスタマイズダイアログから使用できる、新しい[全画面表示ツールバーボタン](https://bugzil.la/206544)があります。

## 関連情報

- [MozillaZine フォーラム: Mozilla 1.9.2 / Firefox 3.6 テーマの変更](https://forums.mozillazine.org/viewtopic.php?f=18&t=975065)
- [テーマ](https://web.archive.org/web/20210422190409/https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/Themes)
- [テーマの作成](https://web.archive.org/web/20210506064733/https://developer.mozilla.org/en-US/docs/Archive/Themes/Building_a_Theme)
