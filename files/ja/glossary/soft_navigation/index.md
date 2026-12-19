---
title: Soft navigation (ソフト ナビゲーション)
slug: Glossary/Soft_navigation
l10n:
  sourceCommit: 3f058f207a00078456c19b9de46218af3f084420
---

ソフトナビゲーションとは、{{Glossary("SPA", "単一ページアプリケーション (SPAs)")}} が新しいコンテンツを読み込む際に使用する、クライアントサイドのルーティングナビゲーションのことです。

通常、ウェブページ上のリンクをクリックすると全く新しいページが読み込まれ（"ハードナビゲーション"）、その結果、相当な不要な処理が発生したり、サイト内の類似ページ間を遷移する際に状態が失われたりすることがあります。

モダンな JavaScript フレームワークでは、クライアントサイドルーティングを用いてリンクのクリックをインターセプトし、現在のページのコンテンツを更新し（場合によっては [Fetch](/ja/docs/Web/API/Fetch_API) 呼び出しを行った後）、アドレスバーの URL を更新するとともに、その結果としてのナビゲーションの履歴エントリをプッシュします。

The net effect appears to be a navigation to the user (but hopefully faster than a hard navigation), which the browser will see as the same page.

The {{domxref("PerformanceSoftNavigation")}} and {{domxref("InteractionContentfulPaint")}} APIs allow measurement of soft navigations outside of a framework for performance metrics.

## See also

- [Single-page application](https://en.wikipedia.org/wiki/Single-page_application) (Wikipedia)
- [Understanding client-side JavaScript frameworks](/en-US/docs/Learn_web_development/Core/Frameworks_libraries)
- Related glossary terms:
  - {{Glossary("SPA")}}
- Popular SPA frameworks:
  - [React](https://react.dev/)
  - [Angular](https://angular.dev/)
  - [Vue.JS](https://vuejs.org/)
