---
title: "`browser` モジュール"
short-title: browser
slug: Web/WebDriver/Reference/BiDi/Modules/browser
l10n:
  sourceCommit: 1db2c61210860e17e452e21122280b76a7dcffb6
---

**`browser`** モジュールには、ブラウザーを管理するコマンドが含まれます。たとえば、クライアントウィンドウ、ユーザーコンテキスト、ダウンロードの動作を管理するコマンドがあります。

## クライアントウィンドウ

クライアントウィンドウは、OS レベルのブラウザーウィンドウです。ビューポート（ウェブコンテンツが表示される領域）と、アドレスバーやツールバーなどのブラウザー UI 要素を含みます。

各クライアントウィンドウには、次のプロパティがあります。

- 一意な文字列識別子 (`clientWindow`)。
- ウィンドウが通常、最大化、最小化、全画面表示のどの状態にあるかを示す `state`。
- ウィンドウが OS からのキーボード入力を受け取れるかどうかを示す `active` 状態。
- 画面の左端からの `x` 座標と上端からの `y` 座標で表される位置。単位は {{glossary("CSS pixel", "CSS ピクセル")}}です。
- {{glossary("CSS pixel", "CSS ピクセル")}}単位の `width` と `height` で表されるサイズ。

クライアントウィンドウの一覧は[`browser.getClientWindows`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getClientWindows)で取得でき、状態は[`browser.setClientWindowState`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/setClientWindowState)で変更できます。

## ユーザーコンテキスト

ユーザーコンテキストは、ブラウザー内にある 0 個以上の最上位コンテキスト（タブ）の集合です。同じユーザーコンテキスト内のタブは、Cookie やセッションデータなどのブラウザーストレージを共有します。一方、異なるユーザーコンテキスト内のタブは互いに完全に分離され、ブラウザーデータを共有しません。タブがないユーザーコンテキストは、空のユーザーコンテキストと呼ばれます。

各ユーザーコンテキストには、一意な文字列識別子（ユーザーコンテキスト ID）があります。ブラウザーには常に ID が `"default"` のデフォルトのユーザーコンテキストがあり、削除できません。

異なるユーザーコンテキストに属する複数のタブは、同じ[クライアントウィンドウ](#クライアントウィンドウ)を共有できます。

たとえば、通常のブラウザータブは `"default"` ユーザーコンテキストに属します。
別のコンテナーで開いたタブは、異なるユーザーコンテキストに属します。
どちらのタブも同じクライアントウィンドウに表示される場合がありますが、Cookie とセッションデータは完全に分離されています。

ユーザーコンテキストは、[`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext)で作成し、[`browser.removeUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/removeUserContext)で削除できます。

## コマンド

- [`browser.close`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/close)
- [`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext)
- [`browser.getClientWindows`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getClientWindows)
- [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts)
- [`browser.removeUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/removeUserContext)
- [`browser.setClientWindowState`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/setClientWindowState)
- [`browser.setDownloadBehavior`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/setDownloadBehavior)

## イベント

`browser` モジュールに関連するイベントはありません。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
