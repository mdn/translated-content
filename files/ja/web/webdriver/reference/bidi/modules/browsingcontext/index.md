---
title: "`browsingContext` モジュール"
short-title: browsingContext
slug: Web/WebDriver/Reference/BiDi/Modules/browsingContext
l10n:
  sourceCommit: a0ec5a931fb40d9307d096de83c1d4d10f0d6ea6
---

**`browsingContext`** モジュールには、コンテキストを管理するコマンドとイベントが含まれます。

## コンテキスト

コンテキストは、タブ、iframe、ポップアップなど、文書を読み込むことができる移動先です。
各コンテキストには、コンテキスト ID と呼ばれる一意な文字列識別子があります。コマンドやイベントでコンテキストを参照するために使用します。

コンテキストには 2 種類あります。

- **最上位コンテキスト**
  - : 親を持たないコンテキストで、ブラウザーのタブまたは独立したウィンドウに対応します。
    最上位コンテキストは[ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)に属し、[クライアントウィンドウ](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#クライアントウィンドウ)内に存在します。
- **子コンテキスト**
  - : {{HTMLElement("iframe")}}など、最上位コンテキスト内に入れ子になっているコンテキストです。
    子コンテキストは、[`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)によって親の子として返されます。

たとえば、ブラウザーウィンドウを開いて `https://example.com` に移動すると、独自のコンテキスト ID を持つ最上位コンテキストが作成されます。
そのページに `https://other.com` を読み込む `<iframe>` が含まれる場合、その最上位コンテキストの下に入れ子になった子コンテキストが作成されます。
新しいタブを開くと、独自のコンテキスト ID を持つ 2 番目の最上位コンテキストが作成されます。
[`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)を呼び出すと、両方の最上位コンテキストが返されます。最初のコンテキストには子コンテキストがあります。

## コマンド

- [`browsingContext.activate`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/activate)
- [`browsingContext.captureScreenshot`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/captureScreenshot)
- [`browsingContext.close`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/close)
- [`browsingContext.create`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create)
- [`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)
- [`browsingContext.handleUserPrompt`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/handleUserPrompt)
- [`browsingContext.locateNodes`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/locateNodes)
- [`browsingContext.navigate`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/navigate)
- [`browsingContext.print`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/print)
- [`browsingContext.reload`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/reload)
- [`browsingContext.setViewport`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/setViewport)
- [`browsingContext.startScreencast`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/startScreencast)
- [`browsingContext.stopScreencast`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/stopScreencast)
- [`browsingContext.traverseHistory`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/traverseHistory)

## イベント

- [`browsingContext.contextCreated`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/contextCreated)
- [`browsingContext.contextDestroyed`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/contextDestroyed)
- [`browsingContext.domContentLoaded`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/domContentLoaded)
- [`browsingContext.downloadEnd`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/downloadEnd)
- [`browsingContext.downloadWillBegin`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/downloadWillBegin)
- [`browsingContext.fragmentNavigated`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/fragmentNavigated)
- [`browsingContext.historyUpdated`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/historyUpdated)
- [`browsingContext.load`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/load)
- [`browsingContext.navigationCommitted`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/navigationCommitted)
- [`browsingContext.navigationFailed`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/navigationFailed)
- [`browsingContext.navigationStarted`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/navigationStarted)
- [`browsingContext.userPromptClosed`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/userPromptClosed)
- [`browsingContext.userPromptOpened`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/userPromptOpened)

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
