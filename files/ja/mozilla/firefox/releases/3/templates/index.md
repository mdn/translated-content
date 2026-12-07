---
title: Firefox 3 のテンプレート
slug: Mozilla/Firefox/Releases/3/Templates
l10n:
  sourceCommit: 0c81cbce5f95a0be935724bcd936f5592774eb3a
---

Firefox 3 では、テンプレートが大幅に改善されました。主な改善点は、[カスタムクエリープロセッサー](https://web.archive.org/web/20180309091530/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XUL/How_to_implement_a_custom_XUL_query_processor_component)<sup>(英語)</sup>を使って、RDF 以外の種類のデータソースも処理できるようになったことです。これを可能にする新しいクエリー構文が導入されました。また、SQL ([mozStorage](https://web.archive.org/web/20210401045303/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Storage)<sup>(英語)</sup>) と XML のデータソースにも組み込みで対応しています。テンプレートで利用できる新機能の詳しい説明は、[こちらのページ](https://wiki.mozilla.org/XUL:Template_Features_in_1.9)<sup>(英語)</sup>を参照してください（[Firefox バグ 285631](https://bugzil.la/285631)）。

## その他のテンプレートの改良

- 結果がルールに一致するかどうかをより細かく制御するため、関係条件が追加されました。例えば、特定の文字列で始まる、または終わる結果や、ほかの値より前または後にある結果を一致させられます。
- 再帰を防ぎ、結果を 1 階層だけ生成するための `dont-recurse` フラグが追加されました。
- 出力項目を表す結果オブジェクトを取得するための API が、テンプレートビルダーに追加されました。
- XUL のソートサービスがより堅牢になり、コンテンツツリーと非コンテンツツリーの両方を以前より適切に[並べ替えられる](https://web.archive.org/web/20201028214819/https://developer.mozilla.org/en-US/docs/Archive/Mozilla/XUL/Template_Guide/Sorting_Results)<sup>(英語)</sup>ようになりました。また、テンプレートを使わずに構築されたコンテンツも並べ替えられるようになりました（[Firefox バグ 335122](https://bugzil.la/335122)）。

## 関連情報

- [Firefox 3 開発者向けリリースノート](/ja/docs/Mozilla/Firefox/Releases/3)
