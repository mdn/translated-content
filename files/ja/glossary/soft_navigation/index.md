---
title: Soft navigation （ソフトナビゲーション）
slug: Glossary/Soft_navigation
l10n:
  sourceCommit: 3f058f207a00078456c19b9de46218af3f084420
---

ソフトナビゲーションは、{{Glossary("SPA", "シングルページアプリケーション（SPA）")}} が新しいコンテンツを読み込むために使う、クライアント側のルーティングによるナビゲーションです。

通常、ウェブページのリンクをクリックすると完全に新しいページが読み込まれます（「ハードナビゲーション」）。これは相当な無駄な作業を招くことがあり、サイト内の似たページ間を移動するときに状態が失われます。

現代の JavaScript フレームワークはクライアント側のルーティングを使ってリンクのクリックを横取りし、現在のページのコンテンツを更新し（[Fetch](/ja/docs/Web/API/Fetch_API) 呼び出しを行った後かもしれません）、アドレスバーの URL を更新しながら、そのナビゲーションの履歴状態エントリーをプッシュします。

最終的な効果は、ユーザーにはナビゲーションに見えます（ただしハードナビゲーションより高速であることが望まれます）が、ブラウザーからは同じページとして見えます。

{{domxref("PerformanceSoftNavigation")}} および {{domxref("InteractionContentfulPaint")}} API を使うと、フレームワークの外でもソフトナビゲーションをパフォーマンス指標として測定できます。

## 関連情報

- [シングルページアプリケーション](https://en.wikipedia.org/wiki/Single-page_application)（Wikipedia）
- [クライアント側 JavaScript フレームワークの理解](/ja/docs/Learn_web_development/Core/Frameworks_libraries)
- 関連する用語集の用語:
  - {{Glossary("SPA")}}
- 人気のある SPA フレームワーク:
  - [React](https://react.dev/)
  - [Angular](https://angular.dev/)
  - [Vue.JS](https://vuejs.org/)
