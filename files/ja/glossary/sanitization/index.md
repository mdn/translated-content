---
title: Sanitization (サニタイゼーション)
slug: Glossary/Sanitization
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

**サニタイゼーション (sanitization)** とは、入力文字列から、セキュリティ攻撃に利用されうる要素を取り除く処理のことです。ウェブにおいては通常、HTML を含む文字列入力から、攻撃者が{{glossary("Cross-site_scripting", "クロスサイトスクリプティング (XSS)")}}攻撃を仕掛けるために利用できる要素を取り除くことを指します。これには {{htmlelement("script")}} のような要素や、`onerror` のようなイベントハンドラー属性が含まれます。

[HTML Sanitizer API](/ja/docs/Web/API/HTML_Sanitizer_API) は、ウェブにおける HTML のサニタイゼーションを組み込みでサポートしています。開発者は [DOMPurify](https://github.com/cure53/DOMPurify) のような信頼できるサードパーティ製ライブラリを使うこともできます。サニタイゼーションを正しく実装するのは難しいため、開発者は通常、自分でサニタイゼーションのロジックを実装すべきではありません。

## 関連情報

- [XSS のサニタイゼーション](/ja/docs/Web/Security/Attacks/XSS#sanitization)
- [HTML Sanitizer API](/ja/docs/Web/API/HTML_Sanitizer_API)
- 関連する用語集の項目:
  - {{Glossary("Cross-site scripting")}}
