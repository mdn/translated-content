---
title: New Window
slug: Web/WebDriver/Reference/Classic/Commands/NewWindow
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_New Window_ [コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、ウィンドウまたはタブの型を持つ新しい最上位ブラウジングコンテキストを開き、新しい [WebWindow](/ja/docs/Web/WebDriver/Reference/WebWindow)のハンドルと作成された型を含む辞書を返します。要求された型をブラウザーが作成できない場合は、代替の型で作成を試みます。

## 構文

| メソッド                                           | URI テンプレート                   |
| -------------------------------------------------- | ---------------------------------- |
| [`POST`](/ja/docs/Web/HTTP/Reference/Methods/POST) | `/session/{session id}/window/new` |

### URL 引数

- `session id`
  - : セッションの識別子です。

### ペイロード

入力はオブジェクトです。

- `type`
  - : 最上位ブラウジングコンテキストの要求された型です。

### レスポンス

レスポンスのペイロードはオブジェクトです。

- handle
  - : 新しい [WebWindow](/ja/docs/Web/WebDriver/Reference/WebWindow)のハンドルです。
- type
  - : 作成された最上位ブラウジングコンテキストの型です。

### エラー

- [`invalid session id`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidSessionID)
  - : セッションが存在しません。
- [`no such window`](/ja/docs/Web/WebDriver/Reference/Errors/NoSuchWindow)
  - : [`window`](/ja/docs/Web/API/Window)が閉じられています。
- [`unexpected alert open`](/ja/docs/Web/WebDriver/Reference/Errors/UnexpectedAlertOpen)
  - : [`window.alert`](/ja/docs/Web/API/Window/alert)などのユーザープロンプトが、処理されるまでコマンドの実行をブロックします。
- [`unsupported operation`](/ja/docs/Web/WebDriver/Reference/Errors/UnsupportedOperation)
  - : ドライバーまたはブラウザーが何らかの理由でコマンドに対応していません（新しいタブやウィンドウを作成できない場合など）。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ウィンドウを閉じる](/ja/docs/Web/WebDriver/Reference/Classic/Commands/CloseWindow)コマンド
