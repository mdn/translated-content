---
title: Soft navigation (ソフト ナビゲーション)
slug: Glossary/Soft_navigation
l10n:
  sourceCommit: 3f058f207a00078456c19b9de46218af3f084420
---

ソフトナビゲーションとは、{{Glossary("SPA", "単一ページアプリケーション (SPAs)")}} が新しいコンテンツを読み込む際に使用する、クライアントサイドのルーティングナビゲーションのことです。

通常、ウェブページ上のリンクをクリックすると全く新しいページが読み込まれ（"ハードナビゲーション"）、その結果、相当な不要な処理が発生したり、サイト内の類似ページ間を遷移する際に状態が失われたりすることがあります。

モダンな JavaScript フレームワークでは、クライアントサイドルーティングを用いてリンクのクリックをインターセプトし、現在のページのコンテンツを更新し（場合によっては [Fetch](/ja/docs/Web/API/Fetch_API) 呼び出しを行った後）、アドレスバーの URL を更新するとともに、その結果としてのナビゲーションの履歴エントリをプッシュします。

実質的な効果としては、ユーザーへのナビゲーション（ただし、ハードナビゲーションよりは高速であることが望ましい）が行われ、ブラウザー側では同一ページとして認識されるようです。

{{domxref("PerformanceSoftNavigation")}} および {{domxref("InteractionContentfulPaint")}} API を使用すると、パフォーマンス指標の計測において、フレームワーク外でのソフトナビゲーションを測定できます。

## 関連情報

- [シングルページアプリケーション](https://ja.wikipedia.org/wiki/%E3%82%B7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%9A%E3%83%BC%E3%82%B8%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3) (Wikipedia)
- [Understanding client-side JavaScript frameworks](/en-US/docs/Learn_web_development/Core/Frameworks_libraries)
- Related glossary terms:
  - {{Glossary("SPA")}}
- Popular SPA frameworks:
  - [React](https://react.dev/)
  - [Angular](https://angular.dev/)
  - [Vue.JS](https://vuejs.org/)
