---
title: Hash routing （ハッシュルーティング）
slug: Glossary/Hash_routing
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**ハッシュルーティング**は、シングルページアプリケーション（SPA）で、ページ全体を再読み込みすることなくナビゲーションや状態の変化を管理するために使われるクライアント側の手法です。

## 歴史的背景

初期の SPA は、ページを再読み込みせずに URL の[パス](/ja/docs/Web/URI/Reference/Path)部分を変更できませんでした。これを回避するために、開発者は**ハッシュベースの SPA ルーティング**を使いました。これは、URL の `#` 記号に続く部分である「[フラグメント](/ja/docs/Web/URI/Reference/Fragment)」にルートを格納するものです。よくあるパターンには `#/profile` や `#!/profile` がありました。アプリケーションは [`window.location.hash`](/ja/docs/Web/API/Location/hash) を継続的に確認し（後に対応したブラウザーでは [`hashchange`](/ja/docs/Web/API/Window/hashchange_event) イベントを監視し）、ユーザーのナビゲーション中のフラグメントの変化を検出しました。SPA はフラグメントが変わるたびにビューを更新しました。

## 制限

このアプローチはサーバーの設定が不要でしたが、制限もありました。{{glossary("bfcache", "back/forward")}} のサポートは限定的で、ハッシュベースの URL を持つページは適切にインデックスされず（検索エンジンはフラグメントを無視しました）、結果として得られる URL は雑然としていると見なされました。

ハッシュベースのルーティングは現在、レガシーな手法と考えられています。使われるとしても、非常に古いブラウザー向けのフォールバック、またはサーバー側のルーティングを設定できない静的ホスト向けに限られます。

## 現代的な代替手段

2012 年までに、すべての主要ブラウザー（Chrome 5、Safari 5、Firefox 4）が [History API](/ja/docs/Web/API/History_API) に対応しました。SPA は [`pushState()`](/ja/docs/Web/API/History/pushState)、[`replaceState()`](/ja/docs/Web/API/History/replaceState)、[`popstate`](/ja/docs/Web/API/PopStateEvent) イベントを使ってブラウザーの履歴スタックを操作し、`/profile` のようなパスに直接切り替え、全体を再読み込みせずにビューを更新できるようになりました。これにより、ハッシュフラグメントのないクリーンな URL も可能になりました。
