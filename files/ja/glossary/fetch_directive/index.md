---
title: Fetch directive (フェッチディレクティブ)
slug: Glossary/Fetch_directive
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**{{Glossary("CSP")}} のフェッチディレクティブ**は、{{HTTPHeader("Content-Security-Policy")}} ヘッダーで使用され、特定のリソース種別の読み込み元を制御します。たとえば、CSP の {{CSP("script-src")}} ディレクティブでは、信頼できるスクリプトの読み込み元を許可し、ページ上で実行できるようにします。一方、CSP の {{CSP("font-src")}} ディレクティブは、ウェブフォントの読み込み元を制御します。

すべてのフェッチディレクティブには、CSP の {{CSP("default-src")}} ディレクティブが代替として適用されます。つまり、CSP ヘッダーにフェッチディレクティブがない場合、ユーザーエージェントは CSP の `default-src` ディレクティブを探します。

一覧は[フェッチディレクティブ](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#fetch_directives)で確認できます。

## 関連情報

- 関連用語:
  - {{Glossary("CSP")}}
  - {{Glossary("Reporting directive", "報告ディレクティブ")}}
  - {{Glossary("Document directive", "文書ディレクティブ")}}
  - {{Glossary("Navigation directive", "ナビゲーションディレクティブ")}}
- リファレンス
  - [フェッチディレクティブ](https://w3c.github.io/webappsec-csp/#directives-fetch)<sup>(英語)</sup>（仕様書）
  - {{HTTPHeader("Content-Security-Policy/upgrade-insecure-requests", "upgrade-insecure-requests")}}
  - {{HTTPHeader("Content-Security-Policy/block-all-mixed-content", "block-all-mixed-content")}}
  - {{HTTPHeader("Content-Security-Policy")}}
